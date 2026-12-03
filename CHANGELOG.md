# Changelog

## Unreleased

### Changed

- Prepare the 0.4.0 compatibility fork: upgrade `nkeys` to 0.6 and require
  `curve25519-dalek` >=5.1 to exclude RUSTSEC-2026-0620.
- Raise the minimum supported Rust version and its CI job to 1.88, matching the
  new crypto dependencies. The public `KeyPair` re-export now comes from nkeys 0.6.
- Keep the compatibility tests working with the declared minimum `serde_json`
  version (1.0.0), without raising dependency requirements or weakening assertions.
- Preserve JWT serialization and signing bytes; add signature and retained-seed
  compatibility coverage. No crates.io publication is part of this fork.

- `nkeys` dependency updated to `0.4` ([#6](https://github.com/AircastDev/nats-jwt/pull/6)) - thanks @SuperCoolAlan
- Various lint fixes and msrv set to 1.65 ([#5](https://github.com/AircastDev/nats-jwt/pull/5)) - thanks @dodomorandi
- Don't serialize the permissions map if the allow and deny list are empty ([#2](https://github.com/AircastDev/nats-jwt/issues/2))

## v0.2.0 (2022-07-08)

### Added

- Add expires field to the jwt claims

### Changed

- `issued_at` field on the jwt claims is now an i64 to match expires, and the go implementation
- `nkeys` and `sha2` updated to `0.2` and `0.10` respectively

## v0.1.0 (2021-07-25)

### Added

- Initial implementation with support for User, and Account JWT creation
