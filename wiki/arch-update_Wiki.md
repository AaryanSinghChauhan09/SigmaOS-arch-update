# SigmaOS-arch-update Component Wiki

Update notifier and management. Check for and install system updates with desktop notifications. Inspired by Arch Linux arch-update.

## Overview

SigmaOS-arch-update is a SigmaOS component. **Kind:** system_service · **Category:** sigmaos

**Provides:** `system_service`

**Depends on:** `sigmaos-pacman` `sigmaos-checkupdates`

**License:** GPL-3.0-or-later · **Maturity:** Stable

**Test evidence:** Shell script syntax validated

## Engineering principles

SigmaOS components follow fleet-wide rules: single responsibility,
fail-fast errors, secure defaults, SOLID/GRASP, DRY/KISS/YAGNI,
AAA + FIRST testing, SigmaOS identity only, GPL-3.0-or-later, and
`#![forbid(unsafe_code)]` outside kernel/driver modules.

## Development & verification

Run the build/test/lint gates before committing:

```sh
cargo build
cargo test
cargo clippy -- -D warnings
cargo fmt --check
```

See `AGENTS.md` and `COMPONENT.toml` for the full contract and agent rules.

## Roadmap

**Next milestone:** Integration with sigmaos-update-system

## See Also

- [Home](Home.md)
- [SigmaOS connector](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet registry and hub

---

*This page summarizes registry metadata; implementation details are established from the component repository's source, CI, and release evidence.*
