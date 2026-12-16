# Architecture Decisions and Open Questions

This document separates current product decisions from implementation choices that have not yet been approved. A proposal in an open question is not an adopted architecture decision.

## 1. Established product decisions

| Area | Current decision |
|---|---|
| Product | Decentralized P2P digital-asset marketplace |
| Wallet participation | Create, import, or connect a wallet; compatible browser-extension wallets are in scope |
| Seller orders | Sell orders must be backed by reserved or escrowed digital assets |
| Seller control | Seller may cancel or adjust an order only before a buyer is interacting with/claiming it |
| Buyer eligibility | Buyer must have sufficient available HYEX fiat balance for the order's minimum amount |
| Buyer flow | Buyer selects an amount and confirms the trade |
| Settlement experience | Fiat moves from buyer to seller and the escrowed asset moves to buyer without manual seller release |
| Fiat model | Real funds held through banking/regulated partners; HYEX maintains an internal customer-balance ledger |
| Internal transfers | HYEX-to-HYEX fiat settlement occurs on the internal ledger |
| External transfers | Bank/payment rails support deposits and withdrawals |
| Referrals | Referred users should receive preferential discovery of the referrer's relevant ads; secondary feature |
| XP | Daily participation and completed-trade count are intended earning signals; secondary feature |
| KYC-tiered limits | Removed from current product scope |
| HyFi | Deferred; not in current scope |
| Market ambition | Global; no country-first launch assumption is adopted |

## 2. Decisions not yet made

### Digital-asset escrow and custody

- Which chains and assets will be supported first?
- Will HYEX use non-custodial smart-contract escrow, a protocol-native mechanism, a regulated custodian, or a combination?
- How will users authorize order funding and escrow release?
- What happens when an order expires, is cancelled, partially filled, or disputed?
- What confirmation/finality threshold is required before a trade is considered settled?
- Is seller credit finality-first, or will HYEX explicitly support risk-backed provisional credit to reduce perceived settlement latency?
- How will chain fees, failed transactions, congestion, and reorgs be handled?
- Which wallet actions are signed by the user, and which are executed by HYEX infrastructure?

### Fiat operating model

- Which currencies and jurisdictions will be supported at launch?
- Which banks, payment institutions, or regulated partners will provide accounts and payment rails?
- Which legal structure will hold customer funds in each jurisdiction?
- Which entity is responsible for customer-fund safeguarding, payment execution, reconciliation, and regulatory reporting?
- What are the deposit availability, withdrawal, reversal, and dispute policies?

### Cross-system settlement

- What is the precise settlement state machine?
- At what point are buyer funds reserved and then debited?
- At what point is the seller credited?
- What proof of asset delivery is required?
- How does the system recover from partial completion across the fiat ledger and asset escrow?
- Which failures are retryable, compensatable, or require manual exception handling?

### Marketplace rules

- Are orders fixed-price, floating-price, or both?
- How are fees, spreads, minimums, maximums, precision, and partial fills defined?
- Can a seller maintain multiple orders for one asset?
- How are order expiry and stale pricing handled?
- What risk controls apply to suspicious accounts, wallets, and trading patterns?

### Referral and XP rules

- What is the referral ranking weight and how long does it apply?
- Does referral preference apply only to the referred user's feed or to other discovery surfaces?
- How are self-referrals, referral farming, and coordinated abuse prevented?
- What is the XP formula, daily cap, anti-abuse policy, and future utility, if any?

### Technical architecture

- Which parts of the proposed modular-backend reference architecture should be adopted, and when should modules become separate services?
- What are the approved frontend, mobile, backend, ledger, database, messaging, workflow, and infrastructure technologies?
- What is the first production chain and wallet-connectivity standard?
- What are the deployment, key-management, disaster-recovery, and data-residency requirements?
- What are the service-level objectives for order placement, trade confirmation, settlement, deposits, and withdrawals?

## 3. Architecture constraints

Regardless of the eventual stack:

1. The financial ledger must be authoritative for internal fiat balances.
2. A cache or event broker must not authorize financial spending.
3. Asset reservation must prevent double-selling and double-release.
4. Order claims and balance reservations must be concurrency-safe.
5. Every financial or asset-moving operation must be idempotent and auditable.
6. The settlement coordinator must handle cross-system partial failure explicitly.
7. Private keys, signing authority, and custody boundaries must be explicit.
8. Global reads and discovery may be distributed, but financial writes require a clearly defined consistency boundary.
9. Regulatory and safeguarding assumptions must be validated per operating jurisdiction.

## 4. Technology proposals are not approvals

Potential technologies previously discussed include Rust for critical services, TypeScript/NestJS for application services, PostgreSQL for transactional state, Temporal for durable workflows, Kafka for event distribution, Redis for non-authoritative caching, and OpenTelemetry-based observability.

These are candidates only. They must be evaluated against the final custody model, chain requirements, settlement protocol, operational capacity, cost, and security model before becoming binding decisions.

## 5. Current technical proposals

The following documents now define a proposed design for review:

- [Technical architecture](TECHNICAL-ARCHITECTURE.md): logical system boundaries, trust model, data ownership, consistency, deployment shape, and security controls.
- [Trade settlement protocol](TRADE-SETTLEMENT-PROTOCOL.md): trade state machine, order and fiat reservations, escrow release, asset verification, fiat finalization, failure recovery, and acceptance tests.

The proposed workflow reserves buyer fiat before requesting escrow release, verifies asset delivery at the configured chain/custodian finality threshold, and then commits buyer debit and seller credit in one balanced ledger posting. This is a recoverable cross-system protocol, not a claim of technical atomicity across a blockchain and database.

## 6. Change control

When a decision is made:

1. Record the decision and its rationale here.
2. Identify affected product, API, security, and operational documents.
3. Update those documents in the same change where practical.
4. Mark superseded decisions clearly rather than leaving conflicting guidance.
5. Do not promote a proposal to an approved decision without explicit agreement.
