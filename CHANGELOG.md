# Changelog

## 1.2.4

### Patch Changes

- Updated dependencies [4d592a4]
- Updated dependencies [bcfb563]
  - @rhino.fi/sdk@3.7.0

## 1.2.3

### Patch Changes

- Updated dependencies [3bd5ce9]
  - @rhino.fi/sdk@3.6.0

## 1.2.2

### Patch Changes

- Updated dependencies [e24ae7d]
  - @rhino.fi/sdk@3.5.0

## 1.2.1

### Patch Changes

- Updated dependencies [727e40c]
- Updated dependencies [9d65d59]
  - @rhino.fi/sdk@3.4.1

## 1.2.0

### Minor Changes

- 6b07b34: Always populate `destinationAddress` on deposit-address descriptors, as the WDK `SdaDepositAddress` contract requires: `createDepositAddress` fills it from the request or the bound account, and `getDepositAddress` throws `SdaExecutionError` (`reason: FORBIDDEN`) when rhino.fi withholds it from a non-`SECRET_` key. `getSupportedRoutes` now returns `RhinofiSdaRoute[]` (input tokens carry USD limits) and is declared in the generated types

## 1.1.0

### Minor Changes

- 5c414dd: Throw WDK error types: `ValueError` and `NoSuchElementError` are now the `@tetherto/wdk-wallet` classes, `ConfigurationError` extends `ValueError`, `UnsupportedChainError`/`UnsupportedTokenError` extend `SdaError`, and `SdaExecutionError` extends `ProviderError` with a `reason`. `RhinofiProtocolError` and `NoSuchElementError#id` are removed. Unrecognized transfer statuses now map to `pending` instead of `processing`. README gains WDK compatibility, Known limitations, Examples and Support sections

### Patch Changes

- Updated dependencies [fb7dbb0]
- Updated dependencies [ba55886]
- Updated dependencies [87d9e5d]
  - @rhino.fi/sdk@3.4.0

## 1.0.1

### Patch Changes

- 3ec8703: Add the official "Built with WDK" badge to the README, bump `@tetherto/wdk-wallet` to `1.0.0-beta.19` and `bare-node-runtime` to `1.5.0`, and pin patched `axios`, `ws` and `uuid` through npm `overrides`
- Updated dependencies [3ec8703]
  - @rhino.fi/sdk@3.3.0

## 1.0.0

### Patch Changes

- fe7b5ce: Bump dependencies

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0-beta.1] - Unreleased

Initial release: the WDK `SdaProtocol` implementation backed by rhino.fi Smart
Deposit Addresses.
