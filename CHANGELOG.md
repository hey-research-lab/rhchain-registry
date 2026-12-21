# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## 0.3.0 — 2026-12-21

The published registry carries the five entries added since 0.2.0: 30 entries, 96 contract addresses.

- Data: `virtuallock` (Virtuallock's TokenLock, VestingVault and AirdropEscrow, from its own developers page), added on 2026-11-11: the first locker entry.
- Data: `goton` (goton's launch factory, Uniswap v4 graduator, hook and router, from its own contracts page, each an exact match on Sourcify), added on 2026-12-13 by @pacong12 (#14).
- Data: `defiagent` (DeFiAgent's launch factories, routers, lockers and the rest of its 21 contracts, from its own contracts repository's deployment page, each an exact match on Sourcify), added on 2026-12-20 by @chainloom (#16).
- Data: `hoodini-explorer` (the hoodini block explorer, from ethereum-lists/chains and its own docs; no contracts), added on 2026-12-19 by @robert-schmidt (#15).
- Data: `firstlight-sequencer-feed` (FirstLight's keyed sequencer feed, headers stream, transactions stream and submission endpoint, from its own docs; no contracts), added on 2026-10-27 by @idatsy (#6). Its notes follow FirstLight's docs as of 2026-12-21, which now say how keys are issued. 30 entries, 96 contract addresses.
- Security: dependency updates, development install only. vite moves to 8.4 as a devDependency (GHSA-p4f5-76q4-ffq7; vitest takes it as a peer, which a pnpm override does not reach), and pnpm overrides move cross-spawn to 7.1 (GHSA-w3gc-668g-rf8f, GHSA-m6qr-m48x-3xhh) and minimatch to 11.0.8 or later (GHSA-c859-jr93-m5j4). Runtime dependencies are unchanged.

## 0.2.0 — 2026-11-03

- Security: `zod` moves from `^3.24.1` to `^4.6.7` (GHSA-mrhx-c7xc-m3w5, memory exhaustion on large arrays, fixed only in 4.6.6). The exported schemas are now zod 4 schemas, hence the minor bump. Validation results and issue codes are unchanged; zod's own fallback messages in `schema_violation` issues read differently.
- Data: the published registry carries the BlockVectra RPC entry added on 2026-10-25 (npm 0.1.1 has 24 entries, this release 25).
- Development: vitest 4.1.12; `fast-uri` held at ^3.1.9 by a pnpm override (dev-only advisory through ajv).
- Development: vitest 4.1.11 / tsup 8.5.1, with esbuild held at ^0.28.1 by a pnpm override; clears dev-only advisories in the test and build toolchain. No runtime change.

## 0.1.1 — 2026-10-02

- The validator names every forbidden phrase in a field in one run (`"audited", "safe", "trusted" are not registry wording`) instead of one per run. New export `findAllForbiddenWording`.
- Issue templates (bug, idea) with private security reporting and HEY corrections linked.

## 0.1.0 — 2026-10-02

Initial release.

### Added

- Registry entry format (`schemaVersion` 1): JSON Schema `schema/registry-entry.v1.json` and zod
  schemas, nine type folders, required public `sources[]`, Robinhood Chain (4663) only.
- Validator covering duplicate ids, duplicate addresses across the registry, malformed addresses,
  EIP-55 checksums, zero/dead addresses, chain ids other than 4663 (`unsupported_chain`), unsafe
  or non-normalised URLs, missing sources, unknown type folders, unknown keys, prototype keys,
  canonical formatting, unsafe text and verdict wording.
- Build producing `dist/registry.json` and `dist/addresses.json` deterministically; CI fails when
  the committed copies are stale.
- Library API `getEntry`, `findByAddress` (either case, CAIP-10), `list(type)`, with the data
  inlined; CLI `rhchain-registry lookup | get | list | validate` with `--json`.
- 24 seed entries (68 contract addresses): Uniswap v2, v3 and v4 and the Liquidity Launchpad from
  Uniswap's deployment pages; Universal Router, Permit2 and Doppler; fifteen launchpads; the
  Robinhood Chain explorer and public RPC from Robinhood's chain documentation.
