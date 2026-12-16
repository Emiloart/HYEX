# HYEX Technical Architecture

**Status:** Proposed reference architecture. The product requirements are established; implementation technologies and custody choices remain subject to approval.

## 1. Architectural objective

HYEX must coordinate a P2P exchange between two different settlement domains:

- A digital-asset domain, where seller assets are reserved in an escrow mechanism and ultimately delivered to the buyer.
- A fiat domain, where customer entitlements are recorded in HYEX's internal ledger and actual funds are held through banking or regulated partners.

The system must make the user journey feel immediate without pretending that a blockchain transaction and an internal database transaction share one atomic commit.

The architecture therefore prioritizes:
- Explicit custody and signing boundaries.
- A strongly consistent fiat ledger.
- Concurrency-safe order and balance reservations.
- A durable settlement state machine.
- Idempotent commands and event processing.
- Independent verification of asset delivery.
- Recoverability after partial failure.
- A clear audit trail for every financial and asset movement.

## 2. Trust and decentralization model

The word *decentralized* must be used precisely.

Wallet ownership and digital-asset escrow may be decentralized or non-custodial, depending on the selected chain and escrow design. The fiat wallet described in this project is an internal ledger backed by funds held through banking or regulated partners. That layer necessarily introduces trusted operators, partner dependencies, and jurisdiction-specific obligations.

HYEX should disclose these boundaries clearly:
- Connecting an external wallet does not itself transfer custody.
- Depositing assets into an escrow contract does commit those assets to the contract's rules.
- A HYEX fiat balance is a ledger-recorded customer entitlement, not a direct on-chain asset.
- The settlement coordinator may have authority to initiate or authorize escrow release. That authority is a critical trust boundary and must be constrained, monitored, and auditable.
- A banking partner's account balance is not a substitute for the customer-level HYEX ledger.

Do not claim that the entire platform is trustless or fully decentralized while HYEX controls fiat settlement or an escrow release authority.

## 3. Logical system boundaries

### A. Client applications

Web and mobile clients provide:
- Account and session management.
- Wallet creation/import and external wallet connection.
- Order discovery and order creation.
- Fiat wallet balance and deposit/withdrawal journeys.
- Trade confirmation and status.
- Transaction and settlement history.

Clients are untrusted. They may request actions and display server-confirmed state, but must never calculate authoritative balances, decide order eligibility, or declare a trade settled.

### B. Identity and access

Responsibilities:
- User identity and account lifecycle.
- Authentication, session management, and device/session risk signals.
- Wallet-to-account association.
- Authorization for order, wallet, and financial actions.
- Recovery and account-security workflows.

Wallet connection proves control of a wallet only when the relevant signature challenge is correctly verified. It does not automatically prove a person's legal identity.

### C. Wallet and asset integration

Responsibilities:
- Supported-chain and asset registry.
- Wallet connection and signature verification.
- Transaction construction and broadcast where applicable.
- Escrow funding and release adapters.
- Chain event ingestion and confirmation/finality tracking.
- Asset reservation reconciliation.

Keep chain-specific behavior behind adapters. The domain model should not assume that all chains have identical transaction finality, account models, token standards, fee mechanics, or contract capabilities.

### D. Marketplace

Responsibilities:
- Sell-order creation, validation, publication, editing, and cancellation.
- Price, quantity, minimum, maximum, and precision rules.
- Order reservation and remaining-quantity accounting.
- Buyer eligibility checks.
- Atomic order claims and partial-fill accounting.
- Search, sorting, and discovery.

An order is not executable until its asset backing is independently verified as secured. Marketplace search results are projections; the authoritative claim operation must revalidate the order and buyer.

### E. Fiat ledger

Responsibilities:
- Per-user, per-currency accounts.
- Available and reserved balance accounting.
- Double-entry journal and posting rules.
- Atomic buyer/seller postings.
- Deposit and withdrawal accounting.
- Fees, adjustments, reversals, and reconciliation references.

The ledger is authoritative for on-platform fiat spendability. It must not depend on Redis, a queue, a client balance, or an asynchronously updated analytics store.

### F. Settlement coordinator

This is the critical workflow boundary.

Responsibilities:
- Create and advance trade settlement workflows.
- Claim order quantity and reserve buyer fiat.
- Request escrow release using a unique settlement authorization.
- Verify asset-delivery evidence and required finality.
- Finalize the fiat ledger posting.
- Handle timeouts, retries, duplicate events, cancellation, and compensation.
- Reconcile workflow state against ledger and chain/custody evidence.

The coordinator owns workflow state, not customer balances. It must use the ledger's posting APIs and the asset adapter's escrow APIs rather than directly modifying their underlying records.

### G. Banking and payment integration

Responsibilities:
- Deposit instructions and payment references.
- Inbound payment verification and credit workflow.
- Outbound payout initiation and tracking.
- Partner webhook authentication and deduplication.
- Statement ingestion and reconciliation.
- Partner-specific exception handling.

Partner-specific logic must not leak into marketplace or trade domain rules.

### H. Notifications and discovery

Notifications, referral ranking, XP, and analytics are downstream consumers of confirmed domain events. They must not be able to alter balances, claim order quantity, authorize escrow release, or change settlement outcomes.

## 4. Recommended initial deployment shape

For an early production system, prefer a **modular backend with explicit domain boundaries** over immediately splitting every domain into independently deployed microservices.

A practical first deployment can contain:
- A versioned API/application layer.
- Marketplace and order modules.
- A dedicated ledger module with restricted database permissions.
- A settlement workflow worker.
- Chain/wallet adapters.
- Banking adapters.
- An outbox/event dispatcher.
- Background reconciliation workers.

Use PostgreSQL as the transactional system of record for marketplace state, workflow state, and the fiat ledger, with clear schema and permission boundaries. The ledger should have stricter write access and migration controls than ordinary application data. If operational or security requirements later justify a separate ledger database/service, the boundaries should already exist.

Use a transactional outbox for publishing committed domain events. Consumers must be idempotent. A message broker can be introduced when throughput, fan-out, or operational isolation justifies it; it is not required to make the initial ledger correct.

A durable workflow engine may be useful for long-running settlement and payout workflows. If adopted, it orchestrates durable state transitions but does not replace ledger transactions, chain finality checks, or reconciliation.

This is a recommended deployment strategy, not an approved language or vendor selection.

## 5. Data ownership and consistency

| Data | Authoritative owner | Consistency requirement |
|---|---|---|
| User/account status | Identity domain | Strong for authorization changes |
| Wallet association | Wallet domain | Strong for ownership/signature changes |
| Supported asset/chain metadata | Asset registry | Versioned; changes controlled |
| Order and remaining quantity | Marketplace | Strong transactional claim |
| Fiat available/reserved balances | Fiat ledger | Strong, serializable-equivalent protection against overspend |
| Ledger journal | Fiat ledger | Atomic, append-only postings |
| Trade workflow state | Settlement coordinator | Durable, monotonic transitions |
| Escrow state | Selected chain/custodian | Verified from authoritative chain/partner evidence |
| Search/feed ranking | Discovery projection | Eventually consistent; never authoritative |
| XP and analytics | Engagement/analytics | Eventually consistent |

A read model may lag. A command that spends fiat, claims an order, or releases an asset must always revalidate against authoritative state.

## 6. Concurrency and idempotency

All state-changing commands need a stable idempotency key and a unique domain operation identifier.

Required protections:
- Atomic conditional order claims; never rely on read-then-write checks from the client.
- Atomic fiat reservations; concurrent requests must not spend the same available balance.
- Unique constraints for one settlement operation per trade and one final ledger posting per settlement.
- Compare-and-swap/version checks for order and trade transitions.
- Deduplication of chain events, partner webhooks, and message deliveries.
- Transactional outbox writes in the same database transaction as the state change they publish.
- Retry policies that distinguish transient failure, permanent rejection, and unknown outcome.

Do not use distributed locks as the only protection for money or order quantity. Database constraints and atomic transactions must enforce the invariants.

## 7. Security boundaries

- Keep signing keys and custody credentials outside application source code and ordinary client storage.
- Separate user wallet signatures from HYEX service-authorized escrow operations.
- Scope escrow release authority to a specific chain, contract, asset, amount, recipient, and settlement identifier.
- Apply key rotation, access review, signing audit, rate limits, and emergency pause/revocation procedures.
- Require strong authorization and dual control for privileged financial adjustments and operational overrides.
- Treat webhooks, chain RPC responses, indexer events, and client-submitted transaction hashes as untrusted until verified.
- Use least-privilege database roles; the application must not have arbitrary journal mutation rights.
- Record actor, reason, correlation ID, before/after state, and evidence for administrative actions.
- Define incident response for compromised keys, partner outages, ledger anomalies, and chain incidents.

## 8. Observability and operations

Every order, trade, settlement, ledger posting, escrow action, deposit, and withdrawal should carry traceable identifiers.

Monitor:
- Orders backed by unverified or insufficient assets.
- Failed or duplicate order claims.
- Fiat reservation failures and ledger invariant violations.
- Trades stuck in intermediate settlement states.
- Escrow release latency and finality failures.
- Chain/partner event ingestion lag.
- Unmatched bank statement entries and safeguarding coverage gaps.
- Duplicate or uncertain payouts.
- Reconciliation breaks and manual interventions.

Provide operator tooling to inspect evidence and resume safe workflows. Operator tooling must not permit silent state mutation or bypass settlement invariants.

## 9. Deployment and resilience

The financial write path needs a clearly defined consistency region. Begin with one authoritative write region for each ledger/currency domain unless a reviewed architecture proves a safe multi-region write model.

Use backups, point-in-time recovery, tested restore procedures, encrypted transport and storage, secret management, controlled migrations, and disaster-recovery exercises. A backup is not a recovery plan until restoration and ledger reconciliation have been tested.

Global discovery and static content can be distributed independently of the financial write path.

## 10. Architecture decisions still required

Before implementation is locked:
1. Select the first chain and supported assets.
2. Select the escrow/custody model and define who can authorize release.
3. Define fiat partner, currency, and jurisdiction operating model.
4. Approve the settlement state machine in `TRADE-SETTLEMENT-PROTOCOL.md`.
5. Select finality thresholds and chain-event verification strategy.
6. Define recovery, dispute, emergency-pause, and operational override rules.
7. Approve technology choices against team capacity, cost, security, and operating requirements.
8. Define launch SLOs, throughput targets, and disaster-recovery objectives.
