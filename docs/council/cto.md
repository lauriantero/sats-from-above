# CTO Assessment — Sats from Above

*Generated: 2026-02-27 | Full council planning session*

---

## 1. Tech Stack for Lightning Integration

### Recommended Stack (Tier 1)

| Option | What It Is | Fit for Faucet |
|--------|-----------|----------------|
| **LND + Voltage** | Industry-standard Lightning node, cloud-hosted | Best balance of control and operational simplicity |
| **LNbits** | Lightweight wallet/accounts layer on top of a node | Excellent faucet-specific tooling, extensions for exactly this |

### Avoid

| Option | Why Not |
|--------|---------|
| Self-hosted LND/CLN on bare metal | Not a Lightning node operator. Operational burden is significant — full-time job. |
| Custodial provider API (WoS, etc.) | Regulatory risk, no control, can be shut off at any time |
| LDK / Breez SDK | For building wallets, not running a faucet backend |

### Recommendation: LND on Voltage + LNbits

- **Voltage** handles node operations — uptime, backups, peer management, channel opening
- **LNbits** sits on top and provides multi-wallet system + built-in LNURLw faucet extension
- **LND** over CLN: larger ecosystem, more production-hardened, Voltage's primary runtime

**Dependency risk:** Voltage staying in business and LNbits continuing active development. Mitigate by keeping LNbits API calls behind an abstraction layer in the backend.

---

## 2. Custodial vs Non-Custodial

**Faucet wallet (your side): Custodial. Non-negotiable.**

You fund it, you control disbursement, you enforce rate limits. This is an operational requirement.

**User side:**

| Approach | Verdict |
|----------|---------|
| User provides Lightning invoice/LNURL | **Best** — zero regulatory exposure, you never hold user funds |
| In-app custodial user balance | **Do not do this** — makes you a money transmitter, requires KYC |

Onboarding flow should include a "Get a wallet first" step (Phoenix, Muun, Breez). This is a feature, not a limitation — it's aligned with your mission.

---

## 3. Rate Limiting and Anti-Drain Security

### Layer 1 — Identity Verification

| Mechanism | Effectiveness | Friction |
|-----------|--------------|----------|
| Phone number verification (SMS OTP) | High | Medium |
| CAPTCHA (hCaptcha or Turnstile, NOT reCAPTCHA) | Medium | Low |
| Email verification | Low alone | Low |
| OAuth (Google/Apple) | Medium | Low |

**Recommendation:** Phone OTP as primary gate + hCaptcha on every claim.

### Layer 2 — Claim Limits

- Per-account daily/weekly cap (e.g., 500 sats/week)
- Per-phone lifetime cap (e.g., 5,000 sats total)
- Per-IP rate limit (soft — VPN-leaky, but stops naive abuse)
- **Global faucet daily budget ceiling** — hard cap on total daily disbursement. This is your circuit breaker.

### Layer 3 — Behavioral Detection

- Burst of claims from similar IPs or phone ranges → flag and throttle
- Claims always at the same time → flag as automated
- Device fingerprinting → detect same device with multiple accounts
- Lightning node pubkey reuse across "different" accounts → flag

### Layer 4 — Operational Controls

- Alert if balance drops faster than 2x expected daily rate
- Manual approval mode (kill switch puts claims in approval queue)
- Cold storage separation: keep 90% in cold storage, top up weekly

**The hard truth:** A determined attacker will always extract some sats. The goal is to make the attack cost (phone numbers, captchas) exceed the value extracted. At 100 sats/claim (~$0.05), economics already favor you with phone verification.

---

## 4. Backend Architecture

```
                                 +------------------+
                                 |   Voltage Cloud  |
                                 |   (LND Node)     |
                                 +--------+---------+
                                          | gRPC/REST
                                 +--------+---------+
                                 |     LNbits       |
                                 | (Payment Layer)  |
                                 +--------+---------+
                                          | REST API
+-------------+    HTTPS    +-------------+-----------+
|  Frontend   +------------>+   Backend API Server    |
|  (Next.js   |             |  - Phone OTP auth       |
|   PWA)      |             |  - Rate limiting        |
+-------------+             |  - Claim logic          |
                            |  - Balance guard        |
                            |  - Kill switch          |
                            +-------------+-----------+
                                          |
                                    +-----+------+
                                    |  PostgreSQL |
                                    +------------+
```

### Concrete Stack

| Layer | Choice | Why |
|-------|--------|-----|
| Lightning node | LND on Voltage | Managed, no sysadmin |
| Payment layer | LNbits (self-hosted on Voltage) | Faucet extensions, API |
| Backend API | Node.js / TypeScript (Fastify) | Best Lightning ecosystem tooling |
| Database | PostgreSQL | Claims, users, rate limit state |
| Auth | Twilio SMS OTP + hCaptcha | Battle-tested |
| Hosting | Railway, Fly.io, or Hetzner VPS | Not compute-intensive |
| Monitoring | Uptime Kuma + Telegram/Discord alerts | Know when node goes down |

**Rule:** Voltage for the Lightning node. Self-host the backend API. Right separation of concerns.

---

## 5. Web + Mobile Approach

**PWA. Do not build native apps.**

| Factor | PWA | React Native / Flutter | Native |
|--------|-----|----------------------|--------|
| Time to market | Weeks | Months | Many months |
| App store approval | Not needed | Apple will reject a Bitcoin faucet app. Guaranteed. | Same |
| Update cycle | Deploy and done | App store review per change | Same |
| Reach | Any browser | iOS + Android only | Platform-specific |

**The Apple problem is the real killer.** PWA sidesteps it entirely.

For MVP: users paste their Lightning invoice. QR scanning (camera API) can come later — it works in Android PWAs but is inconsistent on iOS Safari.

---

## 6. Long-Term Risks

### Regulatory Classification (High, 6–18 months)
A Bitcoin-distributing app could be classified as a money transmitter (FinCEN in US, MiCA in EU). Crowdfunding makes it worse — now you may be transmitting on behalf of third parties. Consult a crypto-experienced lawyer before launch.

### Lightning Liquidity Death Spiral (Medium, Ongoing)
Faucet only sends outbound. Channels will unbalance. Budget for monthly channel management costs (submarine swaps via Loop or Boltz).

### Becoming a Target (High, Immediately on Launch)
Every faucet in history has faced this. Start with invite-only beta. Do not post publicly on day one. Scale up gradually while tuning anti-abuse.

### Voltage/LNbits Dependency (Medium, Unknown)
Keep channel backup exports. LNbits API behind an abstraction layer.

### Economics Don't Work (Medium, 3–6 months)
Set budgets in sats, not USD. Track cost-per-legitimate-user as north star metric.

### Ghost Town Problem (Medium, 1–3 months post-launch)
Faucets attract free-money seekers. Track whether users actually use the sats. Consider educational content in the claim flow.

---

## Summary: Build Order

| Priority | Item | Effort |
|----------|------|--------|
| 1 | Voltage + LND + LNbits setup | 1–2 days |
| 2 | Backend API with phone OTP + rate limiting | 1 week |
| 3 | Simple PWA with claim flow | 1 week |
| 4 | Monitoring and alerting | 2–3 days |
| 5 | Admin dashboard | 1 week |
| 6 | Legal review (parallel) | — |

**MVP: 3–4 weeks with one developer.** The hard part is anti-abuse and economics, not the technology.
