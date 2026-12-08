# Changelog

All notable changes to Lumengate are recorded here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project aims to follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- `release_many(recipients)`: pays a caller-chosen subset of recipients in one call. It sits between `release` (one recipient) and `release_all` (every recipient), so a large recipient set can be cleared across several transactions rather than relying on a single `release_all` to stay inside the per-transaction resource limits. The whole list is validated before any transfer, so an unconfigured address aborts the call without a partial payout; repeated addresses and recipients owed nothing are handled as no-ops.

## [0.1.0]

### Added

- Initial Lumengate payment-splitter contract for Stellar Soroban.
- `initialize(admin, token, recipients)`: deploys the splitter with a fixed recipient set and share weights. Validates that share weights are non-zero and recipients are non-empty.
- `release(recipient)`: routes the recipient's accrued share of the contract's current token balance to their address. Anyone can call it; funds only ever go to the configured recipients.
- `releasable(recipient)` and `pending_total()`: read-only views returning how much a recipient is owed and the total unallocated balance.
- `releasable_all()` and `pending_total()` batch views for the full recipient set.
- Recipient set fixed at deployment: share weights are immutable after `initialize` to preserve the invariant that past deposits are always split by the weights in force when they arrived.
- `Cargo.lock` committed for reproducible wasm builds.
- GitHub Actions CI: runs `cargo fmt --check`, `cargo clippy -D warnings`, and `cargo test` on every push and pull request.
- Dependabot configuration for Cargo and Actions dependency updates.

[Unreleased]: https://github.com/LumenAnvil/lumengate/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/LumenAnvil/lumengate/releases/tag/v0.1.0
