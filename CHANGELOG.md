# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] - 2026-12-16

### Changed

- **Breaking:** `ic_papi_api::caller::TokenAmount` is now `u128` (was `u64`).
- **Breaking:** `ic-cycles-ledger-client` methods are named like the Candid methods (`icrc_1_*` → `icrc1_*`, `icrc_2_*` → `icrc2_*`, `icrc_3_*` → `icrc3_*`) and return `ic_cdk::call::CallResult<T>` instead of a one-element tuple.
- `ic-cycles-ledger-client` makes its calls with `Call::bounded_wait`.
- `VendorPaymentConfig` implements `CandidType` and `Deserialize`.

### Updated

- Updated candid dependency from 0.10.19 to 0.10.29
- Updated ic-cdk dependency from 0.17.2 to 0.20.1
- Updated ic-ledger-types dependency from 0.13.0 to 0.16.0

## [0.1.1] - 2025-01-27

### Changed

- Promoted 0.1.1-alpha.1 to stable release 0.1.1
- Removed alpha pre-release suffix
- Addressed zizmor linter warnings (excessive permissions and anonymous definitions)

### Updated

- Updated candid dependency from 0.10.13 to 0.10.19
- Updated ic-cdk dependency from 0.17.1 to 0.17.2
- Updated ic-stable-structures dependency from 0.6.7 to 0.6.9

### Added

- Artefacts for publishing on <https://crates.io>.

## [0.1.0] - 2025-01-27

Initial release.
