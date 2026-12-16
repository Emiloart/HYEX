# HYEX Trade Settlement Protocol

**Status:** Proposed protocol for review. This document defines safety requirements and a recommended workflow. It does not assert that a particular chain, escrow contract, custodian, or banking partner has been selected.

## 1. Purpose

A HYEX trade exchanges:
- A specified quantity of a seller's escrowed digital asset.
- A specified amount of the buyer's available fiat balance.

The buyer initiates the trade and confirms it. The seller does not manually confirm payment or release the asset.

The system must ensure:
1. The seller's asset is secured before an order is executable.
2. The buyer's fiat is reserved before the asset is released.
3. The asset is delivered to the intended buyer under the trade's exact terms.
4. Buyer debit and seller credit are posted exactly once.
5. A trade is not reported as complete until both settlement legs are evidenced.
6. Every intermediate state is recoverable and auditable.

## 2. Critical distinction: logical atomicity versus technical atomicity

The fiat ledger and an external chain/custodian are separate systems. They cannot ordinarily participate in one ACID database transaction.

HYEX must therefore implement a durable, recoverable protocol that provides the required business-level safety. The UI may present a single trade, but the backend must represent the separate steps and their evidence.

Do not describe this as a technically atomic cross-system transaction. The intended guarantee is that the system will not knowingly mark a one-sided exchange complete, will retain the buyer's funds reservation while the outcome is uncertain, and will reconcile any irreversible asset delivery to the corresponding seller fiat entitlement.

## 3. Preconditions

Before a buyer can confirm:
- The order is open and has sufficient unclaimed quantity.
- The order's asset backing is verified and remains secured.
- The buyer is authorized to trade the selected asset and currency.
- The buyer's available fiat balance covers the amount and applicable fee.
- The amount satisfies order minimum, maximum, remaining quantity, and precision rules.
- The price/quote is still valid.
- No risk, compliance, or operational hold prevents the trade.
- The buyer has explicitly confirmed the final amount, price, fees, and recipient asset details.

The server must repeat all checks during the authoritative claim operation. Client-side checks are for usability only.

## 4. Recommended state machine

A trade should use explicit, monotonic states. Suggested states:

| State | Meaning |
|---|---|
| `CREATED` | Trade request recorded; no financial or asset movement finalized |
| `CLAIMED` | Order quantity atomically claimed for this trade |
| `FIAT_RESERVED` | Buyer's fiat amount and fee are reserved in the ledger |
| `RELEASE_REQUESTED` | Escrow release authorization/request has been durably recorded |
| `ASSET_SUBMITTED` | Release transaction or custody instruction has been submitted |
| `ASSET_DELIVERED` | Delivery to the exact buyer address/account has met the configured evidence and finality policy |
| `FIAT_SETTLED` | Buyer debit and seller credit have been committed in one balanced ledger posting |
| `COMPLETED` | Both asset delivery and fiat settlement are verified and linked |
| `CANCELLED` | Trade safely cancelled before irreversible asset delivery; reservations released |
| `EXCEPTION` | Outcome is uncertain or requires controlled recovery; funds/assets remain protected |

The state machine must not allow a direct transition from `CREATED` to `COMPLETED`. State transitions must be guarded by persisted evidence and compare-and-swap/version checks.

A chain transaction being submitted is not proof of delivery. An RPC timeout is not proof of failure. A client-supplied transaction hash is not proof of finality.

## 5. Settlement sequence

### Step 1 — Claim order quantity

In one database transaction:
1. Lock or conditionally update the order using its current version.
2. Verify it is open and has enough remaining quantity.
3. Create the trade with a unique trade ID and idempotency key.
4. Reduce the order's unclaimed quantity or increase its claimed quantity.
5. Move the trade to `CLAIMED`.
6. Write the corresponding outbox event.

If the conditional claim fails, return a stale/unavailable order response. Do not create a second claim.

### Step 2 — Reserve buyer fiat

In a ledger transaction:
1. Revalidate the buyer's available balance for the trade currency.
2. Reserve the full fiat consideration and any fee that must be secured.
3. Record a unique reservation tied to the trade ID.
4. Ensure the reservation cannot be reused by another trade or withdrawal.
5. Move the trade to `FIAT_RESERVED` only after the ledger confirms the reservation.

A reservation is not a final debit or seller credit. It protects the funds while the asset leg is resolved.

### Step 3 — Authorize escrow release

The settlement coordinator creates a release instruction bound to:
- Trade ID and unique settlement ID.
- Escrow/order ID.
- Chain and contract/custody domain.
- Asset identifier and exact quantity.
- Exact buyer recipient address/account.
- Expiry or nonce where supported.
- A commitment/hash of the immutable trade terms.

The escrow adapter must reject mismatched, expired, duplicated, or already-consumed authorizations. Release authority must not be a general-purpose key that can transfer arbitrary user assets without policy enforcement.

Persist the release request before submitting it. Retries must reuse the same logical operation and must not create a second asset release.

### Step 4 — Submit and verify asset delivery

Submit the release through the selected escrow mechanism.

The asset adapter must independently verify:
- The transaction/instruction belongs to the expected chain or custody partner.
- The escrow/order identifier matches the trade.
- The exact asset and quantity were transferred.
- The recipient matches the buyer's verified trade destination.
- The operation has reached the configured finality/settlement threshold.
- The release has not already been consumed by another trade.

Only then transition to `ASSET_DELIVERED`.

For an account-based chain, a successful transaction receipt may still require additional confirmation depth or chain-specific finality checks. For a custody partner, use authenticated partner evidence and reconciliation. The policy must be chain-specific.

### Step 5 — Finalize fiat settlement

After `ASSET_DELIVERED` is durably recorded, commit the fiat settlement in one ledger transaction:
- Debit the buyer's reserved amount.
- Credit the seller's fiat account.
- Account for any fee using explicit ledger accounts.
- Consume the reservation.
- Link all postings to the trade and settlement IDs.
- Enforce a unique constraint preventing a second final posting for the same settlement.

The buyer debit and seller credit must be part of the same balanced ledger transaction. The ledger must not expose a partial posting.

If the ledger is temporarily unavailable after asset delivery is verified, retain the trade in a recoverable pending/exception state. The durable asset-delivery evidence and buyer reservation must remain available to recovery workers. The seller's entitlement must be finalized as soon as the ledger recovers; this is a critical operational alert, not a reason to release the buyer's reservation or declare success.

### Step 6 — Complete and publish

When both legs are verified:
1. Move the trade to `COMPLETED`.
2. Update order filled/remaining quantities.
3. Release any unused order reservation according to partial-fill rules.
4. Publish a trade-completed event through the transactional outbox.
5. Update read models, notifications, referral attribution, and XP asynchronously.

Only the settlement domain may emit the authoritative trade-completed event.


## 5A. Product latency versus asset finality

The phrase "instant settlement" needs an explicit service-level definition. Seller-independent automation removes the need to wait for a human seller, but it does not remove chain inclusion, finality, or partner-processing time.

The conservative protocol above makes the seller's fiat credit final after asset delivery satisfies the configured finality policy. The trade may therefore remain in a pending state while the chain confirms the transfer.

If the product requires the seller to receive immediately spendable fiat before full chain finality, that is a different risk model. It would require a deliberately approved provisional-credit mechanism, loss allocation rules, exposure limits, and a recovery/insurance or liquidity policy for reorgs and failed delivery. It must not be introduced as a UI shortcut or by treating an unconfirmed transaction as final.

The product and engineering teams must choose and document one of these policies for each supported chain:
- **Finality-first:** seller's fiat becomes spendable only after the configured asset-finality threshold. Safer, but settlement latency follows the chain.
- **Risk-backed provisional credit:** seller may receive a limited, initially provisional balance after an earlier chain milestone. The provisional amount must not be represented as unconditionally settled, and the system must define who bears loss if the asset transfer is later reversed or invalidated.

The selected policy must be disclosed in the trade status model and reflected in the seller's available versus pending balance.

## 6. Failure and recovery rules

| Failure point | Required behavior |
|---|---|
| Order claim fails | No trade claim; no fiat reservation; no escrow action |
| Fiat reservation fails | Safely release the order claim or expire it through a guarded transition |
| Release request rejected before submission | Keep asset in escrow; release fiat reservation and order claim only after proving no release was submitted |
| Submission times out | Treat outcome as unknown; query by stable operation/transaction identifier before retrying |
| Asset transfer pending | Keep buyer fiat reserved; do not credit seller as settled; continue finality monitoring |
| Asset transfer definitively fails | Verify no release occurred, then cancel safely and release buyer fiat and order claim |
| Asset delivered, ledger unavailable | Keep durable delivery evidence and buyer reservation; retry idempotent ledger settlement; alert operations |
| Ledger settlement succeeds, completion update fails | Reconcile ledger posting by settlement ID and advance trade state; never post again |
| Duplicate chain event/webhook | Deduplicate; no repeated state transition or posting |
| Chain reorganization before configured finality | Do not mark delivered; follow chain-specific recovery policy |
| Chain reorganization after assumed finality | Enter incident/exception handling; do not silently reverse ledger history |
| User closes app or loses connection | Server-side workflow continues; client reconnection reads authoritative state |

A timeout, network disconnect, or worker crash must never be interpreted as proof that an operation failed.

## 7. Cancellation rules

Before an asset release has been submitted, cancellation may be possible if the system can prove:
- No valid release instruction has been consumed.
- No asset transfer is pending or finalized.
- The buyer's fiat reservation can be safely released.
- The claimed order quantity can be restored without violating another claim.

After a release has been submitted, cancellation is not automatic. The system must first resolve the transaction outcome. If delivery has occurred, the trade cannot be treated as cancelled merely because the client timed out or the buyer requested cancellation.

Seller order edits/cancellation are disabled while any active trade claim or unresolved settlement references the order.

## 8. Partial fills and multiple buyers

Each accepted buyer trade must have its own trade ID, settlement ID, fiat reservation, and asset-release operation.

Order quantity must be allocated atomically:
- `remaining = total - filled - active_claims`
- The sum of active claims must never exceed the unfilled quantity.
- A failed/cancelled claim restores quantity only after the associated settlement is proven not to have delivered the asset.
- A completed fill reduces remaining quantity permanently.

If an order supports multiple concurrent buyers, each claim must reserve a disjoint quantity range or amount. The escrow mechanism must support safe partial releases or a carefully designed aggregate release strategy.

## 9. Required ledger invariants

For each currency and ledger transaction:
- Total debits equal total credits.
- A user's available balance cannot be spent twice.
- A reservation is consumed or released exactly once.
- A trade has at most one final buyer-debit/seller-credit posting.
- Buyer debit and seller credit are committed together.
- Fees are posted to explicit accounts and are not hidden in arithmetic outside the journal.
- Historical postings are not edited or deleted; corrections use compensating entries.

## 10. Required asset invariants

- An executable order is fully backed by secured assets.
- The same asset quantity cannot back multiple active orders.
- Each release authorization is bound to one trade, one asset, one amount, and one recipient.
- An escrowed quantity can be released at most once.
- A release is not considered delivered based only on a client assertion or unverified indexer event.
- The seller cannot withdraw or transfer assets committed to an active order.

## 11. Security and trust requirements

The settlement coordinator's ability to authorize release is a high-impact privilege.

The selected escrow design must define:
- Whether release is controlled by contract conditions, an operator key, multisig, threshold signing, a custodian, or another mechanism.
- How authorization is scoped to immutable trade terms.
- How keys are stored, rotated, revoked, and recovered.
- Whether emergency pause is available and who may invoke it.
- How compromise is detected and how active orders are protected.
- Whether the escrow mechanism can independently enforce expiry, replay protection, amount limits, and recipient binding.

If fiat is held and transferred on HYEX's internal ledger, an on-chain escrow contract cannot independently verify the fiat ledger without a trusted attestation/oracle or a different settlement design. This trust dependency must be disclosed and threat-modelled.

## 12. Operational reconciliation

Run continuous or appropriately frequent reconciliation across:
- Trade state versus fiat reservation/posting state.
- Trade state versus escrow contract/custodian state.
- Order remaining quantity versus active claims and completed fills.
- Escrowed asset totals versus open order liabilities.
- Seller fiat credits versus verified asset deliveries.

Every mismatch must create an actionable exception with evidence, timestamps, identifiers, and an assigned recovery path. Reconciliation must not silently mutate financial records.

## 13. Decisions required before production

1. Which chain and asset are first?
2. What escrow contract or custody model is used?
3. Who or what authorizes asset release, and what is the compromise model?
4. What finality policy applies to the selected chain?
5. Is the buyer's destination a connected wallet, a HYEX-created wallet, or either?
6. What happens when a user loses access to the destination wallet after confirming?
7. Which fees are reserved and when are they recognized?
8. What is the exact order expiry and cancellation policy?
9. Which risk/compliance checks run before order publication and trade confirmation?
10. What operational response time is required for delivered-asset/pending-fiat exceptions?

## 14. Acceptance tests

The protocol is not implementation-ready until automated tests demonstrate at least:

- Two buyers concurrently attempting to claim the last order quantity: at most one succeeds.
- Two concurrent spends against the same buyer balance: total reservations never exceed available funds.
- Duplicate buyer confirmation: one trade and one reservation.
- Duplicate escrow release request: one asset transfer.
- Duplicate chain event: one state transition.
- Worker crash after asset delivery but before fiat settlement: recovery finalizes one seller credit.
- Worker crash after fiat posting but before trade completion: recovery marks complete without another posting.
- Asset submission timeout with eventual success: no duplicate release.
- Definitive asset failure: buyer reservation and order claim are safely released.
- Partial fill and cancellation: remaining quantity is correct.
- Seller cancellation racing with buyer claim: only one valid transition wins.
- Reconciliation detects mismatched asset and fiat states.
- No path marks a trade complete without verified asset delivery and a final balanced fiat posting.
