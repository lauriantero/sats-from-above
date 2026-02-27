# Lightning Network Primer for Sats from Above

*Generated: 2026-02-27 | Full council planning session*

---

## What is the Lightning Network?

Bitcoin's base layer processes ~7 transactions per second globally. Lightning is a second layer that lets two parties transact directly, instantly, and nearly for free — without putting every payment on the blockchain. Only the opening and closing of a payment channel touches the chain.

For a faucet: Lightning is what makes sending tiny amounts (hundreds or thousands of satoshis) economically viable. A $0.001 on-chain payment would be eaten by fees. On Lightning, it works fine.

---

## Core Concepts

### Channels

A Lightning channel is a direct financial relationship between two nodes. To open one, one or both parties lock Bitcoin into a 2-of-2 multisig on-chain. That amount becomes the channel's total capacity. The two parties can then send value back and forth instantly by updating a shared balance ledger — no blockchain until they close.

**Analogy:** A bar tab. You hand over $100 at the start of the night (on-chain funding). You and the bartender settle drinks back and forth (Lightning payments). At the end, you settle up (closing transaction).

### Liquidity: Outbound vs Inbound

**This is the single most important concept for your faucet.**

Every channel has two sides:

- **Outbound capacity:** Bitcoin on your side. What you can send.
- **Inbound capacity:** Bitcoin on the counterparty's side. What you can receive.

A faucet sends money out constantly. Every payment drains your outbound and increases the counterparty's outbound (your inbound). When outbound hits zero, you cannot send until you refill.

A fresh channel you fund entirely yourself starts with 100% outbound and 0% inbound. That is ideal for a faucet.

### Routing

Not every two nodes have a direct channel. Lightning finds a path through intermediate nodes. Each hop deducts a tiny fee. If no route has sufficient liquidity along the entire path, the payment fails.

For your faucet: users' wallets may not have a direct channel to your node. Your payment routes through intermediaries. Maintain channels to well-connected, high-liquidity routing nodes (ACINQ, Bitrefill, WoS) to maximize routing success.

### Nodes

A Lightning node is software that manages channels, routes payments, monitors the blockchain for cheating, and communicates with the Lightning network. Running a node means running software 24/7. Popular implementations: **LND** (Lightning Labs), **Core Lightning** (Blockstream), **Eclair** (ACINQ).

---

## What a Lightning Wallet Actually Is

### Custodial wallets

User has an account with a company (Wallet of Satoshi, Strike). The company runs the node. The user trusts the company with their funds — exactly like a bank. Simple UX. Not your keys.

### Non-custodial wallets

User controls their own keys. Two sub-types:

- **Full node wallets** (LND, CLN with a frontend): Full sovereignty, high operational burden.
- **Light client / LSP-backed wallets** (Phoenix, Breez): User holds keys, delegates channel management to a Lightning Service Provider (LSP). Practical middle ground most modern mobile wallets use.

### For your faucet

Your faucet backend needs to be a **node wallet** — it must control its own channels and have outbound liquidity to push payments. The user receiving sats can use anything.

**Critical:** Your node is a **hot wallet**. Private keys live on an internet-connected server. This is inherent to Lightning — you cannot sign payments from cold storage in real time. Design your security model around this constraint.

---

## Faucet-Specific Concepts

### Why outbound liquidity is everything

Your faucet has one job: push sats out. Outbound capacity is your operational fuel. When it hits zero on a channel, that channel is dead for sending. Options to refill:

1. Close the channel and open a new one (costs on-chain fees, takes time)
2. **Submarine swap** (Loop Out via Lightning Labs, or Boltz Exchange) — move on-chain Bitcoin back into outbound capacity without closing the channel
3. Maintain multiple channels so when one drains, others have capacity

### What happens when a channel runs dry

Payment fails at routing time. User sees "payment failed." That is a bad experience.

Mitigation: multiple channels to well-connected nodes. When one drains, others pick up routing.

### Refill mechanics

Your refill loop is the operational heartbeat:

- **Loop Out** (Lightning Labs): Drain sats from Lightning to an on-chain address, swap back in. Outbound restored.
- **Boltz Exchange**: Similar submarine swap, no KYC.
- **Reserve threshold**: Never let any channel drop below 20% outbound remaining before triggering a refill.

### Dust limits and minimum payment size

Lightning has a minimum payment size (dust limit ~354 sats for most implementations). Keep claim amounts above **1,000 sats** to stay comfortably clear of edge cases.

### Invoice expiry

Lightning invoices are time-limited (typically 1 hour). If a user submits an expired invoice, payment fails. Your claim flow must complete within seconds, not minutes. Consider supporting Lightning Addresses (LNURL) in addition to BOLT11 invoices — they're more user-friendly and avoid expiry issues.

---

## Key Risks Specific to Lightning

### Hot wallet exposure
Private keys on an internet-connected server. If the server is compromised, an attacker can drain your channels. **Mitigation:** Keep the Lightning wallet funded at only the operational budget. Replenish frequently from cold storage.

### Force-close attacks
If a counterparty misbehaves, you may need to force-close a channel. Funds are locked for a time-lock period (typically 144 blocks / ~24 hours, up to 2 weeks). Reduced sending capacity during that window.

### Watchtower requirement
If your node goes offline while a counterparty tries to cheat (broadcast an old channel state), you can lose funds. A watchtower monitors the chain on your behalf and broadcasts a penalty transaction if cheating is detected. **Non-negotiable with real money.**

### Routing failure cascades
Payments to certain wallets may fail repeatedly even when you have outbound capacity — due to network-wide liquidity imbalances. This is a known operational reality. Your faucet needs retry logic and clear error messaging.

### Fee rate spikes
Opening and closing channels requires on-chain transactions. During mempool congestion, on-chain fees spike. Budget flexibility to delay non-urgent channel operations.

### Implementation bugs and updates
LND, CLN, and Eclair have CVEs and breaking changes. Running a node means staying current on security patches.

---

## What "Real Money on Lightning" Means Operationally

Day-to-day node operations involves:

- Monitoring channel health (online? outbound capacity?)
- Watching payment failure rates (signals routing problems)
- Refill operations (submarine swaps when outbound drops below thresholds)
- Node software updates (security patches)
- Backup management — Lightning requires frequent Static Channel Backup (SCB) exports. Restoring from an old backup without accounting for new channel state can result in fund loss.
- Peer management (close poorly performing channels, open new ones)
- On-call awareness (node outage at 3am during a traffic spike is a real scenario)

### Realistic operational budget (small faucet)

- On-chain reserve for channel opens/closes: 0.01–0.05 BTC minimum
- Hot wallet Lightning balance: expected weekly payout + 50% buffer
- Time: 1–3 hours/week once stable, more during first month

---

## What to Learn Next

1. **Managed Lightning node services vs. self-hosted** — Voltage.cloud, Nodl. This is the first decision-forcing choice.
2. **LSP APIs** — OpenNode, Alby, LNbits as a service. The build-vs-buy question.
3. **LNURL and Lightning Address protocols** — UX layer for faucets. LNURL-withdraw is the standard faucet protocol.
4. **BOLT 11 vs BOLT 12 invoices** — BOLT 12 is newer, reusable, better privacy. Wallet support growing.
5. **Regulatory considerations** — MSB/money transmission implications in your jurisdiction.

---

## References

- [Lightning Network — Bitcoin Wiki](https://en.bitcoin.it/wiki/Lightning_Network)
- [BOLT Specifications](https://github.com/lightning/bolts)
- [Lightning Labs Loop](https://lightning.engineering/loop/)
- [Boltz Exchange](https://boltz.exchange/)
- [Voltage — Managed Lightning Node Hosting](https://voltage.cloud/)
- [LNURL Specification](https://github.com/lnurl/luds)
- [Mastering the Lightning Network (free book)](https://github.com/lnbook/lnbook)
