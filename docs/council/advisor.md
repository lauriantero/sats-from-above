# Advisor Assessment — Sats from Above

*Generated: 2026-02-27 | Full council planning session*

---

## 1. Is This Worth Building?

### The case for it

Lightning onboarding is a genuine problem. The friction of acquiring your first sats is a real barrier. A faucet solves a specific, narrow problem with a clear success metric: did a new user complete their first Lightning transaction?

### The case against it

The onboarding problem is increasingly solved by wallets, not faucets. Competing solutions:

- **Wallet of Satoshi** and similar custodial wallets that bundle onboarding
- **Strike, Cash App, River** — users can receive Lightning payments with no prior setup
- **Existing faucets** that have been running for years and have already solved the abuse problems you haven't solved yet
- **Exchanges with zero-fee Lightning withdrawals** (Kraken, Bitfinex) — buy $1 of Bitcoin, withdraw instantly

**Verdict: Conditionally worth building.** Only if it serves a specific community or platform you own, where you control distribution. A generic public faucet will drain your wallet, get abused, and have near-zero differentiated value.

---

## 2. Highest-Priority Risks

### Risk 1: Financial drain through abuse — CRITICAL

A Lightning faucet is a machine that pays people. Without rigorous controls, it will be drained within hours of launch by:

- Automated claim scripts
- Sybil attacks (many fake accounts)
- VPN/Tor/proxy cycling to defeat IP rate limiting
- Collusion (users sharing bypass techniques)

The blast radius of getting this wrong = entire funded wallet balance.

**This risk must be fully designed and tested before the wallet is funded with anything meaningful.**

### Risk 2: Legal and regulatory exposure — HIGH

You are distributing money. In many jurisdictions this touches:

- **Money transmission licensing** — Operating a value-transmitting service may require a Money Transmitter License (MTL) in each US state. The threshold is not "significant money" — it's "transmitting value on behalf of others."
- **KYC/AML requirements** — If classified as a financial service, you may be required to collect identity information.
- **Sanctions compliance** — OFAC requires you to not transmit value to sanctioned individuals. Not optional.
- **Gift/prize regulations** — Giving money contingent on actions can be classified as a lottery or sweepstakes in some jurisdictions.

**You need a legal opinion before launch. Not a blog post. An actual lawyer with fintech/crypto experience.**

### Risk 3: Lightning node operational risk — HIGH

Running a Lightning node requires: channel liquidity management, uptime monitoring, fee management, on-chain Bitcoin reserves, backup and recovery procedures. If you use a third-party API instead, you have custodial risk and API availability risk.

### Risk 4: Application security — HIGH

A funded wallet exposed to the internet is a high-value target. Attack vectors: API key exposure, insecure rate limiting, IDOR vulnerabilities, race conditions in claim processing (double-spend your own faucet).

### Risk 5: Wallet balance management — MEDIUM

If the wallet empties unnoticed, the faucet breaks. If you overfund it and it's compromised, you lose more. Monitoring and automated alerting are required, not optional.

---

## 3. What Should NOT Be Built in V1

These are scope creep traps. Each one is a project in itself.

- **Do not build your own Lightning node.** Use a managed API (LNbits, Alby, OpenNode). Running a node is a full-time operational concern.
- **Do not build a social/referral system.** Referral programs are abuse vectors.
- **Do not build points, leaderboards, or gamification.** They drive abuse sophistication before you've stabilized the basics.
- **Do not build mobile-native apps.** A mobile-responsive web app is sufficient. App Store review for Bitcoin/Lightning apps is a significant barrier.
- **Do not build in-app custodial user wallets.** Never hold user funds. Pay out to user-provided invoices or LNURL immediately.
- **Do not build multi-currency or multi-chain.** Bitcoin Lightning only.
- **Do not build a complex admin dashboard.** Balance display + kill switch is enough for v1.

---

## 4. Critical Questions — Answer Before Writing Code

### Financial
- What is the maximum you are willing to lose entirely if this is abused or compromised? That number is your funded wallet hard ceiling.
- How will you fund the wallet? What is the replenishment process?
- What is the per-claim amount and frequency limit? Have you modeled 10,000 claims per day financially?

### Legal
- Have you spoken to a lawyer in your jurisdiction about whether distributing Bitcoin via an app constitutes money transmission?
- Are you in the US? MTL requirements vary dramatically by state.
- What is your OFAC/sanctions screening plan?

### Technical
- Which Lightning provider will you use? What are their rate limits, fees, and terms for faucet-style usage?
- What is your anti-abuse mechanism beyond IP rate limiting?
- What is your incident response plan if the wallet is being drained at 3am?

### Strategic
- Who is the **specific** target audience? "Anyone interested in Lightning" is not sufficient.
- What does success look like at 30 days and 90 days?
- Is there a platform or community you own that this feeds into?

---

## 5. Go / No-Go Recommendation

**Conditional No-Go at current state of definition.**

The idea is legitimate. The no-go is because the preconditions for safe operation are not in place. The risk of building before they are is material.

**Five things that must be true before this becomes a Go:**

1. **Legal sign-off** from a fintech/crypto-experienced attorney in your jurisdiction. Hard prerequisite.
2. **A specific target community** that gives you controlled distribution.
3. **A defined financial exposure ceiling** — maximum wallet balance you're prepared to lose entirely.
4. **An abuse control design** reviewed by someone with security experience.
5. **A Lightning provider selected** with terms that permit faucet usage.

When all five are satisfied: Medium-risk project with reasonable chance of real value for a specific audience.

**The biggest trap:** You are a platform product owner, not a Lightning developer. The temptation will be to focus on the product experience. The existential risks — legal, financial, abuse — are non-technical and will cause real harm if addressed out of order.

**Do not fund the wallet before questions 1 and 3 have answers.**
