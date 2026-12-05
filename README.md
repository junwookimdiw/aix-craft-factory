# aix-craft-factory

> **한국어 요약.** 여러 대의 머신을 사설 네트워크로 묶어 로컬 추론, 자체 AI 게이트웨이, 로그 파이프라인을 운영하는 개인 셀프호스팅 AI 랩입니다. 운영은 역할이 나뉜 Grok Bot 팀이 맡고, 사람은 승인 지점에서만 개입합니다. 이 문서는 개념 수준의 소개이며 구현, 장비, 모델, 내부 식별자는 공개하지 않습니다.

A personal, self-hosted AI lab, operated day to day by a team of Grok Bot agents.

## Background

I work at CJ as a backend engineer and also do software architecture. I use [Cursor](https://cursor.com) across that work, and I use the same tools to design and run this lab.

## What it is

```mermaid
flowchart LR
  Human[Human operator] --> Bots[Grok Bot team]
  Bots --> Control[Control plane<br/>AI gateway, git, logs, alerts]
  Bots --> Work[Workstation]
  Control -->|admit / relay| Infer[Local inference host]
  Bots --> Gov[Git-based governance]
```

- **Local inference.** Models run on a private inference host, not a public API. Production and experimental models are kept strictly apart, and new models are qualified in isolation before they can serve traffic.
- **AI gateway, log pipeline, and alerts.** See Projects below. Operational alerts go to a central channel with cooldowns.
- **Governance as code.** Machine inventory, serving profiles, and agent rules live in Git as the single source of truth. Agents work read-only by default, never touch secrets, and stop at an approval gate before any destructive or production change. Every unit of work ends with a written closeout of what was done, what was verified, and what is still open.

## Projects

### AI gateway
An internal, OpenAI-compatible control plane in front of local inference. It handles auth, policy, model aliases, bounded queues, and relay. Admission is explicit and fails closed: during maintenance windows, or when a model isn't actually loaded, requests are refused instead of reported as healthy.

### LogCraft
A nightly pipeline that turns a day of raw operational and agent logs from several machines into one durable daily summary. Each machine collects and refines its own logs in chunks through the gateway, and a merge step combines them into a single report. Merge failures raise an alert, and a day can be recovered and re-merged on its own. A standalone from-scratch redesign in Rust has just started, focused on resumable chunks, retry queues, and a smaller footprint on the control-plane host.

### Context Bridge
Session closeout and shared memory for agents. When a unit of work ends, the agent records what was done, what was verified, what is still open, and what must not be inferred beyond the evidence. Open human decisions are kept there too, so the next agent or session picks up from facts instead of guessing.

### AIX Bot
A modular assistant that brings conversation, native agents, and tools together in one bot, with a Rust core and a Flutter mobile app. A local end-to-end slice runs today; the production backend is still being chosen.

### Unified Vault
An encrypted vault for credentials and keys. Local qualification is done; product rollout is next.

### LoomCraft
An app builder that connects design, a visual builder, backend generation, and deployment in one loop. The design-to-builder loop is tested locally; operational rollout is next.

### AI Portal
The product shell meant to bring these tools together behind one entry point.

More experiments are in progress, including a creative studio, a model lab, and a multi-agent council, but they are early or paused.

## The Grok Bot team

| Agent | Role |
| --- | --- |
| Front-door bot | Incident diagnosis and recovery, gateway and governance changes, commits, session closeout. |
| Infra monitoring bot | Read-only watch of resources, disk, services, upgrades and security. Hands issues to the front-door bot. |
| Scheduling, research and web bots | Calendar, routines, and bounded research, with no authority over production. |

Humans stay in the loop for destructive changes, production promotions, and anything that spends money.

## Status

Personal lab, actively operated. Implementation lives in private repositories; this page is a public overview.

GitHub: [junwookimdiw](https://github.com/junwookimdiw)
