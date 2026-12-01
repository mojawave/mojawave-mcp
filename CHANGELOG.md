# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.4.0] - 2026-12-01

- Pin `mcp<2`: mcp 2.x removed `mcp.server.fastmcp`, so a fresh install of earlier versions failed to start.

- Resellers: set `MOJAWAVE_ON_BEHALF_OF=<customer id>` to make every tool act as that customer (its wallet and sender IDs). One server per customer; the model cannot switch customers. Email tools answer `ON_BEHALF_NOT_SUPPORTED` in this mode. **Requires the backend with on-behalf sending.**

## [0.3.5]

- `send_sms` sends a stable `Idempotency-Key` across its automatic retries, can leave the sender out (account default applies), and tells the model that a `queued` status is normal.


## [0.3.4] - 2026-09-02

### Fixed
- `verify_signature` compared the raw `X-MojaWave-Signature` header directly
  against the computed hex digest, never stripping the header's `sha256=`
  prefix — every legitimate signature failed verification. Fixed and added a
  regression test that signs with the real prefixed header format.

## [0.3.3] and earlier

Not tracked — see `git log` for history prior to this file.
