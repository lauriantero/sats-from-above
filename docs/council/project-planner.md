# Project Plan — Sats from Above

*Generated: 2026-02-27 | Full council planning session*

---

## MVP Scope

The absolute minimum to ship a working, secure faucet:

1. A single web page where a user submits a Lightning invoice (BOLT11) or Lightning Address
2. Backend validates the request, checks rate limits, executes payment, records the claim
3. Owner can see wallet balance and recent claims, and can pause the faucet
4. System refuses to pay out if wallet balance is below a safe floor
5. No secrets in source code. Infrastructure documented. Repo pushed to GitHub.

That is it. Everything else is post-MVP.

---

## Feature List

### MVP Features

| # | Feature | Notes |
|---|---------|-------|
| 1 | Claim page (web) | Single-page UI where user claims sats |
| 2 | Lightning invoice/address input | User pastes BOLT11 invoice or Lightning Address |
| 3 | Payment execution | Backend pays via connected Lightning node |
| 4 | Claim gating / abuse prevention | Phone OTP + CAPTCHA + IP rate limiting |
| 5 | Claim cooldown | Per-identity rate limiting with time window |
| 6 | Admin dashboard (basic) | Wallet balance, recent claims, kill switch |
| 7 | Kill switch | Owner can halt all payouts instantly |
| 8 | Wallet balance floor guard | Auto-pause if balance drops below configured floor |
| 9 | Secrets management | API keys never in source code |
| 10 | Basic logging and alerting | Know when something goes wrong |
| 11 | Documentation | README, setup guide, security notes |
| 12 | GitHub repo | Public repo with CI, license |

### Post-MVP Features

| # | Feature | Notes |
|---|---------|-------|
| 13 | LNURL-withdraw support | Cleaner UX — user scans QR, wallet pulls payment |
| 14 | Mobile PWA polish | Installable, offline-capable |
| 15 | Social login gating | Twitter/X, GitHub, Nostr identity |
| 16 | Proof-of-work challenge | CPU puzzle to slow bots |
| 17 | Analytics dashboard | Claim volume, success rate, abuse patterns |
| 18 | Auto top-up notifications | Alert when wallet needs refilling |
| 19 | Nostr integration | Post claim events to a Nostr relay |
| 20 | Crowdfunding / donations | Let others fund the faucet |

**Do not build:** Referral system, leaderboard, gamification (all are abuse vectors until baseline is stable).

---

## Major Technical Components

| Component | Description |
|-----------|-------------|
| **Lightning Node / Wallet** | LND on Voltage. Core financial engine. Manages channels and executes payments. |
| **LNbits** | Application layer on top of the node. Multi-wallet, LNURLw faucet extension, REST API. |
| **Backend API** | Node.js/TypeScript (Fastify). Claim logic, rate limiting, auth, admin endpoints, secrets. |
| **Database** | PostgreSQL. Claims, users, rate limit state. |
| **Abuse Prevention** | Phone OTP + hCaptcha + IP rate limiting + behavioral signals. First-class security control. |
| **Frontend PWA** | Next.js. Claim page, onboarding copy, admin view. Mobile-responsive. |
| **Infrastructure** | Railway or Fly.io. TLS, secrets, CI/CD. |
| **Monitoring** | Uptime Kuma + Telegram/Discord alerts. |

---

## Task Breakdown

### Phase 0 — Decisions (1–3 days)

| Task | Effort | Depends On |
|------|--------|------------|
| Choose Lightning backend provider | Small (decision) | Nothing |
| Choose backend tech stack | Small (decision) | Nothing |
| Choose frontend framework | Small (decision) | Nothing |
| Choose database | Small (decision) | Hosting choice |
| Set up GitHub repository | Small | Nothing |

### Phase 1 — Core Plumbing (1–2 weeks)

| Task | Effort | Depends On |
|------|--------|------------|
| Scaffold backend project | Small | Phase 0 |
| Scaffold frontend project | Small | Phase 0 |
| Set up hosting and infrastructure | Medium | Phase 0 |
| Integrate Lightning node / LNbits API | Medium–Large | Phase 0 |
| Implement claim database schema | Small | Backend scaffold |

### Phase 2 — Business Logic (1 week)

| Task | Effort | Depends On |
|------|--------|------------|
| Implement claim API endpoint (POST /claim) | Medium | Lightning integration, DB |
| Implement abuse prevention and rate limiting | Medium | DB |
| Implement wallet balance floor guard | Small | Lightning integration |
| Implement kill switch | Small | Claim endpoint |

Critical: `POST /claim` must be **idempotent** — duplicate submissions must not trigger double payments. Use payment hash as idempotency key.

### Phase 3 — UI and Admin (1 week)

| Task | Effort | Depends On |
|------|--------|------------|
| Build claim page UI | Medium | Frontend scaffold, claim API |
| Build admin dashboard (MVP) | Medium | Balance guard, kill switch |
| Set up logging and alerting | Small | Claim endpoint |

### Phase 4 — Hardening and Launch (3–5 days)

| Task | Effort | Depends On |
|------|--------|------------|
| Security hardening pass | Medium | All of Phase 2–3 |
| End-to-end testing on testnet/signet | Medium | All of Phase 2–3 |
| Write documentation | Medium | All implementation |
| Initial GitHub release (v0.1.0) | Small | Docs and tests |

**Do not compress Phase 4.**

---

## Critical Path

```
Lightning provider decision
    → Backend scaffold + Lightning integration
        → Abuse prevention + Balance guard
            → Security hardening
                → Testnet validation
                    → Launch
```

Everything else (frontend, admin UI, documentation) is parallelizable around this spine.

---

## Parallel Tracks

| Track | Tasks |
|-------|-------|
| A — Backend core | Scaffold → Lightning → DB → Claim endpoint → Rate limit → Balance guard → Kill switch |
| B — Frontend | Scaffold → Claim page UI (can mock backend) |
| C — Infrastructure | Hosting → Logging/alerting |
| D — Documentation | Write incrementally alongside all tracks |

Tracks B, C, D are unblocked once Phase 0 is complete.

---

## Risk Register

| Risk | Severity | Mitigation |
|------|----------|------------|
| Lightning node operations knowledge | High | Start with managed API (LNbits on Voltage), not self-hosted |
| Abuse and drain | High | Abuse prevention is P0, not a nice-to-have |
| Payment idempotency | High | Use payment hash as idempotency key, explicit crash recovery |
| BOLT11 invoice expiry | Medium | Validate expiry on submission; prefer Lightning Address/LNURL for UX |
| Custodial API counterparty risk | Medium | Keep wallet balance low; top up frequently |
| Regulatory exposure | Medium | Legal review before public launch |
| Mobile wallet compatibility | Low | Test against Phoenix, WoS, Breez before launch |

---

## Total Estimate

**4–6 weeks solo, sustainable pace. 2–3 weeks moving fast.**
