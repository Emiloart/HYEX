# HYEX — Hybrid Exchange

HYEX is a decentralized peer-to-peer digital-asset marketplace built around wallet connectivity, asset escrow, and instant internal fiat settlement.

The product is designed to let users trade directly through marketplace orders without requiring the seller to manually approve a buyer's payment or release an asset after each trade. A seller publishes an order backed by reserved digital assets. An eligible buyer accepts the order, specifies an amount, and confirms the trade. HYEX coordinates the corresponding fiat-ledger settlement and release of the escrowed asset.

## Documentation

- [Product model](docs/PRODUCT-MODEL.md) — users, wallets, orders, eligibility, trade lifecycle, referrals, and XP.
- [Settlement and fiat ledger](docs/SETTLEMENT-AND-FIAT-LEDGER.md) — fiat custody model, internal ledger, deposits, withdrawals, and settlement invariants.
- [Technical architecture](docs/TECHNICAL-ARCHITECTURE.md) — system boundaries, data ownership, consistency, security, and deployment shape.
- [Trade settlement protocol](docs/TRADE-SETTLEMENT-PROTOCOL.md) — settlement state machine, fiat reservation, escrow release, finalization, and recovery.
- [Architecture decisions and open questions](docs/ARCHITECTURE-DECISIONS.md) — decisions already established, architectural constraints, and items that must be resolved before implementation.

## Foundational product principles

1. **Wallet choice:** users can create a HYEX wallet, import a wallet, or connect an external wallet, including compatible browser-extension wallets.
2. **Assets are reserved before an order is executable:** a seller cannot offer the same available asset balance across conflicting active orders.
3. **Buyer eligibility is balance-aware:** a buyer can interact with an order only when their available fiat balance satisfies that order's minimum and maximum purchase constraints.
4. **No seller-side release step:** the intended trade journey does not depend on a seller manually confirming payment or releasing the asset.
5. **Internal fiat settlement:** HYEX-to-HYEX fiat transfers are recorded in the HYEX ledger. External banking rails are used for deposits and withdrawals, not for each internal trade.
6. **Financial correctness precedes speed:** the user experience should feel immediate, but no implementation may create an unbacked fiat credit, release an asset twice, or leave a trade settled on only one side.

## Scope discipline

The current product focus is the P2P marketplace and its settlement foundations. HyFi integration and KYC-tiered trading limits are not part of the current scope. Referral-based discovery and XP are secondary product features, not prerequisites for the core trading flow.

HYEX has a global adoption ambition. No launch country, licensing route, custody structure, blockchain, or final technology stack is declared by this repository yet. Those choices require explicit product, technical, operational, and jurisdiction-specific review.
