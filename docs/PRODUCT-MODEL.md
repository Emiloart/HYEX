# HYEX Product Model

## 1. Product definition

HYEX is a decentralized P2P digital-asset marketplace. Users publish sell orders backed by digital assets reserved for those orders. Eligible buyers purchase from those orders using available fiat value in their HYEX fiat wallet.

The defining interaction is **buyer-initiated, seller-independent settlement**: once the buyer accepts an order and confirms the trade, HYEX coordinates the fiat balance transfer and the release of the escrowed digital asset. The seller is not expected to manually confirm receipt of payment or release the asset.

This is a product-level requirement. It does not, by itself, determine whether the digital-asset escrow is implemented through a smart contract, a protocol-level escrow, or another custody arrangement. That decision remains open.

## 2. Wallet participation

A user may:

- Create a wallet through HYEX.
- Import an existing wallet.
- Connect an external wallet, including a compatible browser-extension wallet.

Wallet support must distinguish wallet ownership, connection, signing authority, and custody. Connecting a wallet must not be represented as transferring custody to HYEX. The product must clearly disclose which actions require a signature and which assets, if any, are held by an escrow contract or custodian.

The supported chains, assets, wallet standards, network requirements, and custody boundaries have not yet been finalized.

## 3. Seller order lifecycle

1. The seller selects a supported digital asset and specifies the sell-order terms.
2. HYEX verifies that the seller controls a sufficient eligible balance.
3. The quantity backing the order is reserved or placed into the designated escrow mechanism.
4. The order becomes available to eligible buyers only after the required reservation/escrow condition is satisfied.
5. The seller may cancel or adjust the order only while no buyer is interacting with it and no active trade has claimed any part of its available quantity.
6. When an order is partially or fully consumed, only the unclaimed remainder may remain available, subject to the order rules.

The implementation must prevent double allocation: the same asset units cannot back multiple executable orders or be transferred elsewhere while committed to an active order.

## 4. Buyer eligibility and trade lifecycle

A buyer may interact with an order only when their available fiat balance is sufficient for the order's minimum purchasable amount. The requested amount must also satisfy the order's minimum, maximum, remaining quantity, and applicable precision rules.

Intended journey:

1. The buyer views an eligible sell order.
2. The buyer enters an amount within the order's permitted range.
3. HYEX validates the order state, remaining quantity, buyer's available fiat balance, and applicable risk controls.
4. The buyer confirms the trade.
5. HYEX coordinates the fiat debit from the buyer and corresponding fiat credit to the seller, together with transfer of the escrowed digital asset to the buyer.
6. The trade is marked complete only when the system can prove that both sides of the exchange reached their required settlement conditions.

There is no seller-side payment confirmation, manual release, or required buyer-seller chat step in the intended flow.

### Settlement is one logical operation

The product requirement is immediate, seller-independent settlement. The implementation must nevertheless account for the fact that a fiat ledger and an external blockchain or custody system do not ordinarily share one database transaction.

The settlement coordinator must prevent one-sided completion. It must not permanently debit the buyer and credit the seller while the asset remains unavailable to the buyer; nor may it release the asset while the fiat side is not secured. The exact reservation, commit, finality, retry, and recovery protocol is an architecture decision that must be resolved before production implementation.

## 5. Order and balance constraints

At minimum, the domain model must distinguish:

- Seller's spendable digital-asset balance.
- Digital assets committed to open orders.
- Digital assets claimed by active trades.
- Buyer's available fiat balance.
- Buyer's fiat reserved for an in-progress trade.
- Seller's fiat balance after completed settlement.
- Order quantity, remaining quantity, and active/claimed quantity.
- Trade state and settlement evidence.

An available balance is not the same as a total balance. Reserved, pending, or otherwise encumbered value must not be presented as spendable.

## 6. Referrals and discovery

Referral is a secondary growth feature.

A user may invite another trader through a referral code or link. The intended benefit is to give the inviter's relevant ads preferential visibility to the referred user, helping friends and existing trading relationships discover one another and bootstrap marketplace liquidity.

Referral ranking must remain scoped and explainable. It must not bypass order eligibility, balance checks, asset reservation, risk controls, or ordinary marketplace protections. The precise ranking weight, duration, abuse controls, and disclosure are not yet specified.

## 7. XP and engagement

XP is a secondary engagement feature. The current intended earning signals are:

- Daily participation.
- Number of completed trades.

XP must not be confused with fiat, a digital asset, a redeemable financial claim, or a settlement balance. The scoring formula, caps, anti-abuse rules, and any future utility remain undecided.

## 8. Explicit scope exclusions

The following are not part of the current core scope:

- KYC-tiered trading limits.
- HyFi integration.
- Seller-side manual release and payment-confirmation workflows.
- Mandatory buyer-seller chat as a condition of settlement.

This does not mean identity, sanctions, fraud, AML, consumer-protection, or other legal obligations can be ignored. Applicable requirements depend on the operating model and jurisdictions in which HYEX operates.

## 9. Product requirements that must remain true

- An order cannot be executable unless its backing assets are secured.
- A buyer cannot claim an order without sufficient available fiat.
- Concurrent buyers cannot claim more than the order's remaining quantity.
- A seller cannot cancel or edit an order after a buyer has claimed it, except through a defined safe cancellation/recovery path.
- A trade cannot be completed twice.
- Retries and duplicate client requests must not duplicate fiat postings or asset transfers.
- The seller must not need to manually release the asset.
- Referral and XP features must never weaken settlement or eligibility rules.
