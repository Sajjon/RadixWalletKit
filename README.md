# RadixWalletKit (archived)

[Alexander Cyon](https://github.com/Sajjon) started RadixWalletKit as a personal project. The project later moved to RDX Works. Development continues in [Sargon](https://github.com/radixdlt/sargon).

Use this archive to read the original Rust wallet code and its tests.

## Where to start

The [workspace manifest](Cargo.toml) lists the Rust crates.
The [profile crate](profile/Cargo.toml) contains the wallet model and its bindings.
Start with [lib.rs](profile/src/lib.rs) for the module layout and the types exported through `prelude`.

## Profile snapshots

[ProfileSnapshotVersion](profile/src/profilesnapshot_version.rs) identifies the JSON snapshot format.
The [v100 module](profile/src/v100/mod.rs) groups the version 100 data types.
Read [profile.rs](profile/src/v100/profile.rs) to see how those types fit together.

Compare the model with the [version 100 fixture](profile/tests/vectors/fixtures/only_plaintext_profile_snapshot_version_100.json).

- [Header](profile/src/v100/header/mod.rs) groups profile identifiers, device information and content hints.
- [Networks](profile/src/v100/networks/profile_networks.rs) collects the profiles for individual networks.
- [Network](profile/src/v100/networks/network/mod.rs) groups accounts, personas and authorized dApps.
- [App preferences](profile/src/v100/app_preferences/mod.rs) defines wallet settings.
- [Factors](profile/src/v100/factors/mod.rs) covers factor sources and instances.

## Addresses

The [address module](profile/src/v100/address/mod.rs) separates address types by entity.

- [Account addresses](profile/src/v100/address/account_address.rs)
- [Identity addresses](profile/src/v100/address/identity_address.rs)
- [Resource addresses](profile/src/v100/address/resource_address.rs)

See [EntityAddress](profile/src/v100/address/entity_address.rs) for the shared interface.
The [decoding helper](profile/src/v100/address/decode_address_helper.rs) handles address decoding.

The account display helper keeps the first four and last six characters.
Use the full address for parsing and serialization.
Treat the placeholders as test data only.

## Wallet operations

[Wallet](profile/src/wallet/wallet.rs) is the entry point for the wallet implementation.

- [Account operations](profile/src/wallet/wallet_accounts.rs)
- [Profile input and output](profile/src/wallet/wallet_profile_io.rs)
- [Storage interface](profile/src/wallet/secure_storage/secure_storage.rs)
- [In-memory storage for tests](profile/src/wallet/secure_storage/ephemeral_secure_storage.rs)

## Language bindings

[UniFFI definitions](profile/src/radix_wallet_kit.udl) describe the foreign-language interface.
The [build script](profile/build.rs) generates the Rust scaffolding.
See [uniffi.toml](profile/uniffi.toml) for binding configuration.

The [Swift account tests](profile/tests/uniffi/bindings/test_account_address.swift) illustrate calls from Swift.
Compare them with the [Kotlin tests](profile/tests/uniffi/bindings/test_account_address.kts).

## Reproducing tests

The [vector tests](profile/tests/vectors/main.rs) use [JSON fixtures](profile/tests/vectors/fixtures).
The [toolchain file](rust-toolchain.toml) pins Rust to `nightly-2024-01-11`.

The archived manifest depends on the `uniffi` branch of `sajjon/rust-url`. Cargo cannot build the crate if that dependency is unavailable.
