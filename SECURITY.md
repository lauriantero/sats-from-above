# Security Policy

## Threat Model

Sats from Above is a Bitcoin Lightning faucet. It controls a funded Lightning wallet. This makes it a financial target.

### Primary Threats

| Threat | Severity | Mitigation |
|---|---|---|
| Faucet drain via automated claiming | Critical | Phone OTP verification, daily per-identity caps, global daily budget ceiling, kill switch |
| Sybil attacks (many fake accounts) | Critical | Phone number verification (numbers cost real money to acquire in bulk) |
| Credential/API key exposure | Critical | Secrets only in environment variables, never in source code |
| Lightning node compromise | High | Hot wallet kept at minimum operational balance; replenished from cold storage |
| Race condition double-payment | High | Idempotent claim endpoint using payment hash as key |
| Admin dashboard compromise | High | Admin endpoints require separate authentication, not exposed to public |
| SQL injection | Medium | Parameterized queries only, ORM-enforced |
| Rate limit bypass via VPN/Tor | Medium | Phone OTP is the primary gate; IP rate limiting is a secondary signal only |

### What Is Not Stored

- Raw Lightning invoices (stripped after payment)
- Full IP addresses (hashed only)
- Private keys (Lightning node keys never touch the application server)

### What Is Stored

- Hashed phone number (for lifetime claim tracking)
- Hashed IP (for anomaly detection)
- Payment amount and timestamp
- Payment status (success/fail)
- Device fingerprint hash

---

## Operational Security

### Hot Wallet Policy

The faucet Lightning wallet holds **only the current operational budget** — approximately one week of expected payouts, plus a 50% buffer. The remainder is in cold storage. The wallet is topped up weekly from cold storage, not pre-loaded with large reserves.

### Balance Floor

The system refuses to process claims if the Lightning wallet balance drops below a configured floor (default: 10,000 sats). This prevents the wallet from draining to zero and triggers an alert to the operator.

### Kill Switch

A kill switch is available to the admin that immediately halts all payouts. This can be activated in seconds and does not require a deployment.

---

## Responsible Disclosure

If you discover a security vulnerability in this project:

1. **Do not open a public GitHub issue.**
2. Email the maintainer directly (contact in GitHub profile).
3. Include a description of the vulnerability and steps to reproduce.
4. Allow reasonable time for a fix before public disclosure.

We take security reports seriously. Real money is on the line.

---

## Dependency Policy

- Dependencies are audited before each release (`npm audit` or equivalent)
- No dependencies with known critical vulnerabilities are permitted in production
- LND/LNbits are kept current on security patch releases
