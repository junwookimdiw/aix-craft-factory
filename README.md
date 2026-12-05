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
- **AI gateway.** An internal, OpenAI-compatible control plane handles auth, policy, aliases, bounded queues, and relay. Admission is explicit and fails closed: maintenance windows and models that aren't actually loaded are refused instead of reported as healthy.
- **Log pipeline and alerts.** A nightly pipeline turns raw operational logs into durable daily summaries. Failures page out to a central alert channel with cooldowns.
- **Governance as code.** Machine inventory, serving profiles, and agent rules live in Git as the single source of truth. Agents work read-only by default, never touch secrets, and stop at an approval gate before any destructive or production change. Every unit of work ends with a written closeout of what was done, what was verified, and what is still open.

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
