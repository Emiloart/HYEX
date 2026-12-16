# Settlement and Fiat Ledger

## 1. Intended fiat model

HYEX uses a hybrid fiat-wallet model:

- **External funds:** customer fiat funds are held through real banking or regulated payment partners in the relevant currency and jurisdiction.
- **Internal wallet:** HYEX maintains an internal ledger representing each customer's entitlement to those funds and their available, reserved, and pending balances.
- **External rails:** bank and payment-rail integrations handle deposits and withdrawals.
- **Internal settlement:** trades between HYEX users move value on the HYEX ledger. They do not require a separate bank transfer between the buyer and seller for every trade.

The internal ledger is not a live mirror of bank account balances. It is the authoritative record of customer-level on-platform balances and postings, backed by safeguarded funds held with the relevant banking or regulated partners and reconciled against those external records.

The legal structure for holding customer funds, including whether omnibus, FBO-style, trust, safeguarding, or another arrangement is appropriate, is jurisdiction- and partner-dependent. No single structure is assumed to be valid globally.

## 2. Logical architecture

### A. Partner-bank and safeguarding layer

This layer holds the actual fiat funds through approved banking or payment partners. Accounts and legal arrangements must be selected per currency and jurisdiction.

Responsibilities include:

- Receiving deposits.
- Executing withdrawals and payouts.
- Providing transaction references, statements, and balance information.
- Supplying authenticated webhooks or other transaction notifications.
- Supporting safeguarding and reconciliation obligations applicable to the chosen model.

### B. HYEX fiat ledger

The internal ledger records customer-level financial entitlements and all on-platform movements.

The ledger should be double-entry and append-only at the journal level. Corrections should be represented by compensating entries rather than rewriting historical financial events.

It must support:

- Per-user and per-currency balances.
- Available, reserved, pending, and other explicitly defined balance states.
- Atomic postings for buyer debit and seller credit.
- Idempotent processing of commands and external events.
- Immutable references linking postings to deposits, withdrawals, trades, fees, and adjustments.
- Auditability and balance reconstruction.
- Reconciliation against partner-bank records and safeguarding liabilities.

The ledger is the source of truth for internal fiat spendability. A cache, queue, analytics store, or bank webhook payload must not independently authorize a spend.

### C. Banking and payment-rail integration

This layer orchestrates external money movement and partner integrations.

Responsibilities include:

- Deposit instructions and virtual-account/reference mapping where supported.
- Deposit notification validation and crediting workflow.
- Withdrawal initiation and status tracking.
- Webhook authentication, deduplication, and replay protection.
- Statement ingestion and bank-to-ledger reconciliation.
- Exception handling for delayed, reversed, duplicated, or unmatched transactions.

## 3. Internal P2P trade settlement

For a completed P2P trade, the intended fiat effect is:

- Debit the buyer's fiat entitlement.
- Credit the seller's fiat entitlement.
- Record both sides in a balanced ledger transaction associated with one unique trade and settlement identifier.

The buyer's funds must be secured against concurrent spending before settlement can complete. The system must not rely on a UI balance check alone.

The product expects the buyer's confirmation to initiate immediate settlement without seller intervention. The settlement coordinator must coordinate that fiat posting with the escrowed digital-asset transfer.

### Cross-system settlement constraint

A blockchain transaction and a PostgreSQL ledger transaction cannot normally be committed as one atomic database transaction. The system therefore needs an explicit settlement protocol.

Before implementation, specify:

- When the buyer's fiat becomes reserved.
- When the buyer debit and seller credit become final.
- When and how the escrowed asset is released.
- What blockchain confirmation/finality threshold is required.
- What happens if the asset transfer is rejected, delayed, reverted, or replaced.
- What happens if the fiat ledger succeeds but the chain operation fails, or vice versa.
- How timeouts, retries, duplicate requests, and process crashes are recovered.
- Whether a trade can be safely cancelled and which party receives each reserved balance or asset.

A durable state machine, unique operation identifiers, idempotent handlers, and reconciliation are required. Do not describe the exchange as technically atomic until the chosen protocol demonstrates the relevant safety properties.

## 4. Deposits

A deposit should not become spendable merely because a client reports that a transfer was initiated.

A deposit workflow should:

1. Identify the intended user and currency from a validated payment reference or partner event.
2. Authenticate and validate the external transaction evidence.
3. Deduplicate the event and enforce idempotency.
4. Apply the appropriate confirmation, risk, and availability policy.
5. Post the deposit to the ledger.
6. Reconcile the posting against partner statements and balances.

The deposit state model must distinguish at least detected, pending, credited, rejected, reversed, and exception states where applicable.

## 5. Withdrawals

A withdrawal must reserve the requested amount before the external payout is initiated.

Expected control flow:

1. Validate the user's available balance, destination, limits, and risk checks.
2. Move the amount from available to reserved/pending in the ledger.
3. Initiate the external payout with an idempotency key.
4. On confirmed success, finalize the ledger debit.
5. On confirmed failure, release the reservation.
6. For an uncertain or delayed outcome, retain a controlled pending state and reconcile before retrying or releasing funds.

A timeout is not proof that a payout failed. Blind retries can create duplicate payouts.

## 6. Financial controls

Production readiness requires, at minimum:

- Double-entry ledger invariants.
- No negative spendable balances unless a deliberately approved product rule permits them.
- Atomic buyer/seller fiat postings.
- Idempotency for all money-moving commands and partner events.
- Unique trade and settlement identifiers.
- Concurrency control for balance reservations and order claims.
- Separation of available, reserved, pending, and settled funds.
- Daily or otherwise appropriately frequent partner-bank reconciliation.
- Safeguarding/liability coverage monitoring.
- Exception queues and operational procedures for unmatched items.
- Tamper-evident audit records and controlled administrative adjustments.
- Role separation and strong authorization for privileged financial operations.
- Monitoring and alerting for ledger imbalance, duplicate events, delayed settlement, and payout anomalies.

## 7. Currency and jurisdiction boundaries

Balances must be currency-specific. A balance in one currency must not be treated as available in another without an explicit, recorded conversion transaction and a defined FX execution model.

Partner selection, safeguarding, customer-fund treatment, payment services permissions, AML obligations, consumer disclosures, and withdrawal rules require jurisdiction-specific legal and compliance review. A global product ambition does not remove these local requirements.

## 8. Non-goals and prohibited shortcuts

- Do not use Redis as the financial source of truth.
- Do not use Kafka or another message broker as the ledger.
- Do not credit deposits solely from unverified client-side claims.
- Do not treat a bank account's displayed balance as a substitute for customer-level ledger records.
- Do not retry uncertain payouts without checking the original operation.
- Do not silently edit or delete historical ledger postings.
- Do not claim that partner-bank funds are safeguarded in a particular legal sense until the actual structure and jurisdiction have been validated.
