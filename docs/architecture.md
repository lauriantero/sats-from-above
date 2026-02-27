# Architecture

## Overview

```
                                 +------------------+
                                 |   Voltage Cloud  |
                                 |   (LND Node)     |
                                 +--------+---------+
                                          |
                                          | gRPC/REST
                                          |
                                 +--------+---------+
                                 |     LNbits       |
                                 | (Payment Layer)  |
                                 +--------+---------+
                                          |
                                          | REST API
                                          |
+-------------+    HTTPS    +-------------+-----------+
|  Frontend   +------------>+   Backend API Server    |
|  (Next.js   |             |                         |
|   PWA)      |             |  - Phone OTP auth       |
+-------------+             |  - Rate limiting        |
                            |  - Claim logic          |
                            |  - Balance guard        |
                            |  - Kill switch          |
                            |  - Admin endpoints      |
                            +-------------+-----------+
                                          |
                                    +-----+------+
                                    |  PostgreSQL |
                                    | (Claims DB) |
                                    +------------+
```

---

## Component Decisions

### Lightning Node: LND on Voltage

**Why Voltage (managed) over self-hosted:**
- Lightning node operations require continuous attention: channel management, liquidity rebalancing, watchtower setup, backups, peer management, security patching
- A self-hosted node is a significant ongoing operational burden for a solo operator
- Voltage handles uptime, backups, and node health monitoring
- LND is chosen over CLN due to larger ecosystem, better tooling, and Voltage's primary support

**Tradeoff accepted:** Dependency on Voltage staying operational. Mitigation: keep regular channel backup exports; the LNbits API layer can be redirected to a new node without application code changes.

### Payment Layer: LNbits

**Why LNbits:**
- Has a native LNURLw (LNURL-withdraw) extension — exactly the protocol needed for a faucet
- Multi-wallet support allows separating the operational wallet from reserves
- REST API is well-documented and has Node.js clients
- Self-hosted on top of the Voltage node, so no additional custodial dependency

### Backend: Node.js / TypeScript (Fastify)

**Why Node.js:**
- Best-in-class Lightning ecosystem tooling (LND gRPC clients, LNbits API clients)
- Fastify provides high performance and excellent TypeScript support
- Team familiarity

**Why not Go:** Go has stronger security properties and lower resource usage, but the Lightning Node.js ecosystem is more mature and moves faster.

### Database: PostgreSQL

**Why PostgreSQL over SQLite:**
- Concurrent connections from multiple processes without locking issues
- Better support for Railway/Fly.io managed database offerings
- Easier to add read replicas if needed later
- Claims database is the system of record — it warrants a production-grade RDBMS

### Frontend: Next.js PWA

**Why PWA over native apps:**
- Apple consistently rejects Bitcoin faucet apps from the App Store
- A PWA works on any device with a browser, including Android and iOS
- Single codebase
- No app store review cycle for updates

**Why Next.js:**
- SSR for initial page load performance
- API routes can proxy backend calls if needed
- Strong TypeScript support
- Large ecosystem

### Authentication: Twilio SMS OTP + hCaptcha

**Why phone OTP:**
- Phone numbers cost real money to acquire in bulk — the highest friction-to-cost ratio for anti-abuse
- Lifetime cap per phone number is the most durable rate limiting mechanism
- Not foolproof (SIM farms exist) but economically unfavorable at small claim amounts

**Why hCaptcha over reCAPTCHA:**
- Privacy-respecting (no Google tracking)
- Comparable effectiveness
- Easier to configure thresholds

### Hosting: Railway or Fly.io

**Why not AWS/GCP/Azure:**
- The backend is not compute-intensive
- Managed Postgres, secrets management, and auto-deploy from GitHub are all built in
- Reduces operational overhead for a solo project

---

## Claim Flow

```
User                    Frontend              Backend              LNbits/LND
 |                          |                    |                     |
 |-- Verify phone (OTP) --> |                    |                     |
 |                          |-- POST /verify --> |                     |
 |                          |<-- session token-- |                     |
 |                          |                    |                     |
 |-- Paste invoice -------> |                    |                     |
 |                          |-- POST /claim ---> |                     |
 |                          |                    |-- Check rate limit  |
 |                          |                    |-- Check balance     |
 |                          |                    |-- Pay invoice ----> |
 |                          |                    |                  [payment]
 |                          |                    |<-- payment hash --- |
 |                          |                    |-- Record claim      |
 |                          |<-- success --------|                     |
 |<-- sats received --------|                    |                     |
```

---

## Anti-Abuse Architecture

Rate limiting is layered — no single layer is sufficient alone.

| Layer | Mechanism | Limit |
|---|---|---|
| 1 | Phone number verification | Required before any claim |
| 2 | Per-phone daily cap | e.g., 500 sats/day |
| 3 | Per-phone lifetime cap | e.g., 5,000 sats total |
| 4 | Per-IP rate limit | Soft — secondary signal, VPN-leaky |
| 5 | Global daily budget ceiling | Hard ceiling on total daily disbursement |
| 6 | Balance floor guard | Refuse claims if balance < floor |
| 7 | Kill switch | Instant halt of all payouts |

Specific limits are configurable via environment variables, not hardcoded.

---

## Security Boundaries

| Asset | Location | Access |
|---|---|---|
| LND node private keys | Voltage managed | Never exposed to application code |
| LNbits admin key | Environment variable (never in source) | Backend only |
| Twilio credentials | Environment variable | Backend only |
| PostgreSQL credentials | Environment variable | Backend only |
| Admin dashboard | Separate auth, not public route | Admin IP allowlist recommended |

---

## Data Retention

| Data | Retention | Notes |
|---|---|---|
| Hashed phone number | Permanent | Required for lifetime cap enforcement |
| Hashed IP | 90 days | Anomaly detection only |
| Payment amount + timestamp | Permanent | Audit trail |
| Raw Lightning invoice | Not stored | Stripped after payment attempt |
| Device fingerprint hash | 90 days | Abuse signal |
