# ADR-001: Lightning Stack Selection

**Date:** 2026-02-27
**Status:** Decided
**Deciders:** CTO Council, Project Owner

---

## Context

Sats from Above requires a Lightning backend to send payments. The key question: build on a self-hosted node or use a managed provider? And which implementation?

## Options Considered

| Option | Description | Pros | Cons |
|---|---|---|---|
| Self-hosted LND | Run LND on a VPS | Full control, no vendor dependency | High operational burden, channel mgmt, watchtowers, backups — full-time job |
| Self-hosted CLN | Run Core Lightning | Plugin-based, flexible | Smaller ecosystem, fewer managed hosting options |
| LND on Voltage | Managed LND node | Operational burden removed, backups handled | Voltage dependency, monthly cost |
| Strike API | Custodial Lightning API | Easiest integration | USD-denominated, vendor lock-in, policy risk |
| OpenNode | Custodial Lightning API | Simple | Custodial counterparty risk, less control |
| LDK / Breez SDK | Embedded Lightning | Deep integration possible | Overkill for a backend faucet, not designed for this use case |

## Decision

**LND on Voltage + LNbits as the application layer.**

- Voltage manages node operations (uptime, backups, peer management)
- LNbits provides the faucet-specific tooling (LNURLw extension) and a clean REST API
- LND is chosen over CLN due to ecosystem size and Voltage's primary runtime support

## Consequences

- Monthly cost for Voltage hosting (~$10–50/month depending on tier)
- Dependency on Voltage staying operational
- Mitigation: regular channel backup exports; LNbits API calls are behind an abstraction layer in the backend (easy to swap provider)
- No Lightning node operational burden on the development team
