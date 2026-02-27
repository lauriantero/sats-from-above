# Sats from Above

A Bitcoin Lightning faucet for onboarding new users to Lightning payments.

Users claim a small number of free satoshis to their own Lightning wallet, enabling them to make their first Lightning payment without having to buy Bitcoin first.

---

## What This Is

- A web PWA (no native app)
- A backend API that interacts with a Lightning node
- A faucet — it sends sats, it does not hold user funds
- An onboarding tool, not a financial service

## What This Is Not

- A custodial wallet
- A crypto exchange
- A multi-currency service
- Production-ready until Phase 4 hardening is complete

---

## Status

> **Pre-development.** Architecture planned, tech stack decided, repo scaffolded. Not yet in active development.

See [docs/council/](docs/council/) for the full planning council outputs.

---

## Architecture Overview

| Layer | Technology | Notes |
|---|---|---|
| Lightning node | LND on Voltage (managed) | Cloud-hosted, no self-managed node |
| Payment layer | LNbits | Faucet extensions, API |
| Backend | Node.js / TypeScript (Fastify) | Claim logic, rate limiting, auth |
| Database | PostgreSQL | Claims, users, rate limit state |
| Frontend | Next.js PWA | Mobile-responsive, no native apps |
| Auth | Twilio SMS OTP + hCaptcha | Primary anti-abuse gate |
| Hosting | Railway or Fly.io | Lightweight, not compute-intensive |
| Monitoring | Uptime Kuma + Telegram alerts | Balance drain and node downtime alerts |

Full architecture details: [docs/architecture.md](docs/architecture.md)

---

## User Flow (MVP)

1. User visits the site
2. Prompted to install a Lightning wallet (Phoenix, Breez, etc.) if they don't have one
3. User verifies phone number (OTP)
4. User pastes their Lightning invoice or Lightning Address
5. Backend validates, checks rate limits, executes payment
6. User receives sats

---

## Security Model

- Users are never custodied — they bring their own wallet
- Faucet hot wallet is kept to weekly operational budget only; replenished from cold storage
- Rate limiting: per-phone daily cap + global daily budget ceiling + kill switch
- Full threat model: [SECURITY.md](SECURITY.md)

---

## Development Setup

> Setup guide coming in Phase 1.

See [docs/setup.md](docs/setup.md) when available.

---

## Documentation

| Document | Description |
|---|---|
| [docs/architecture.md](docs/architecture.md) | Architecture decisions and rationale |
| [docs/council/](docs/council/) | Full council planning outputs |
| [docs/decisions/](docs/decisions/) | Architecture Decision Records (ADRs) |
| [SECURITY.md](SECURITY.md) | Security policy and threat model |

---

## License

MIT
