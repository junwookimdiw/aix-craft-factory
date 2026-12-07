# aix-craft-factory

> **한국어 요약.** 여러 대의 머신을 사설 네트워크로 묶어, 자체 AI 게이트웨이·로그 파이프라인·에이전트 거버넌스를 운영하는 개인 셀프호스팅 랩입니다. 역할이 나뉜 에이전트 팀이 일상 운영을 맡고, 사람은 승인 지점에서만 개입합니다. 이 저장소는 개념과 운영 원칙을 소개하며, 구현·장비·모델·내부 식별자는 공개하지 않습니다.

A personal, self-hosted AI lab: an AI gateway, a log-observability pipeline, and a multi-agent operating model that I design and run myself. Implementation lives in private repositories. This page is the public overview.

## Why this exists

I am an application architect with about 20 years in Korean enterprise systems, mostly payments, settlement and large-scale web platforms.

This lab is how I stay on the operator side of AI systems, not only the user side. I use coding agents every day — including Grok Build and Grok Bot, alongside other tools — and I want the same bars I would expect in enterprise work: clear ownership, fail-closed behavior, an approval gate before anything destructive, and a written closeout of what was actually verified.

## System at a glance

```mermaid
flowchart LR
  Human[Human operator] --> Agents[Agent team]
  Agents --> Control[Control plane]
  Agents --> WS[Workstation]
  Control --> Infer[Private inference]
  Control --> Mem[Shared closeout memory]
  Human --> Gate[Approval gates]
```

The control plane is the AI gateway, Git-based governance, the log pipeline, and alerting. Inference runs on a private host, not a public API. A fuller diagram and the design principles are in [ARCHITECTURE.md](ARCHITECTURE.md).

## What I actually run

### AI gateway
An internal, OpenAI-compatible control plane in front of local inference. It handles authentication, policy, model aliases, bounded queues, and relay. Admission is explicit and fails closed: during maintenance, or when a model is not actually loaded, requests are refused instead of reported as healthy. Production and experimental models are kept apart, and a new model is qualified in isolation before it can serve traffic.

### LogCraft
A pipeline that turns a day of operational and agent logs from several machines into one durable daily summary. Each machine collects and refines its own logs in chunks through the gateway; a merge step combines them. Merge failures raise an alert, and a single day can be recovered and re-merged on its own. Collection is designed to keep going even when inference is temporarily unavailable. A from-scratch redesign in a lower-level language is underway, focused on resumable chunks, retry queues, and a smaller footprint on the control-plane host.

### Multi-agent team, with governance
Day-to-day operation is handled by a small Grok Bot team with a role split. Agents work read-only by default, do not touch secrets, and stop at an approval gate before any destructive or production change, or anything that spends money.

| Agent | Role |
| --- | --- |
| Front-door | Incident diagnosis and recovery, gateway and governance changes, commits, session closeout. |
| Infra monitoring | Read-only watch of resources, disk, services, upgrades, and security. Hands issues to the front-door agent. |
| Scheduling and research | Calendar, routines, and bounded research, with no authority over production. |

### Context Bridge
Shared memory for agents and for the next session. When a unit of work ends, the agent records what was done, what was verified, what is still open, and what must not be inferred beyond the evidence. Open human decisions live there too, so work resumes from facts instead of guesses.

## How I would walk someone through it

A short architecture conversation, not a source tour:

1. **The gateway contract** — how a request is authenticated, routed, or refused, and why fail-closed is safer than a false healthy status.
2. **The daily operating loop** — logs in, one summary out, an alert if the merge fails, and how a single day is recovered without rerunning the whole history.
3. **The human loop** — which actions an agent may take alone, and which ones wait for approval.
4. **The closeout** — how the next session starts from written evidence instead of a long chat history.

I can do this walkthrough in Korean or in English.

## Also in progress

These are real workstreams, at earlier stages, and are not claimed as production products:

- **AIX Bot** — a modular assistant (systems language core, Flutter mobile client). A local end-to-end slice runs today; the production backend is still being chosen.
- **Unified Vault** — an encrypted vault for credentials. Local qualification is done; product rollout is next.
- **LoomCraft** and an **AI Portal** — an app-builder loop and a single entry point for these tools; locally tested or still a product shell.
- Early or paused experiments, including a creative studio, a model lab, and a multi-agent council.

I am also exploring, as product thinking rather than a live customer offering, how a gateway like this could support explicit routing policies such as customer-held keys, clearer retention boundaries, and opt-in fallback. That work is not a production service.

## Status

Personal lab, actively operated. This repository is documentation only.

- GitHub: [junwookimdiw](https://github.com/junwookimdiw)
- X: [JW_Kim_Brandon](https://x.com/JW_Kim_Brandon)
- Email: [junwoo.kim.diw@gmail.com](mailto:junwoo.kim.diw@gmail.com)
