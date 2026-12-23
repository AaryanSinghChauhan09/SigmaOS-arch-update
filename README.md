# SigmaOS-arch-update

Update notifier and management. Inspired by Arch Linux `arch-update`.

## Overview

`sigmaos-arch-update` checks for and installs system updates with desktop notifications. It provides a simple interface to keep your SigmaOS system up to date.

## Features

- **Update checking**: Check for available updates without installing
- **Update installation**: Install updates with confirmation
- **Desktop notifications**: Get notified about updates
- **Verbose output**: Detailed information about updates
- **Force mode**: Skip confirmation for automated updates

## Installation

```bash
./tools-sigmaos.sh install
```

## Commands

`sigmaos-arch-update` — Arch system update tool.

- `check/apply/verbose`

## What's next

- Declared next milestone: Integration with sigmaos-update-system
- Regression-watch: keep parity audits green, respond to fleet issues, and document behavior changes in `wiki/`.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector & registry
- [SigmaOS-meta](https://github.com/AaryanSinghChauhan09/SigmaOS-meta) — fleet status & agent guide
- [SigmaOS-ISO](https://github.com/AaryanSinghChauhan09/SigmaOS-ISO) — bootable images + installers
- [SigmaOS-pacman](https://github.com/AaryanSinghChauhan09/SigmaOS-pacman) — Universal Pacman wrapper for SigmaOS. Delegates to the system's pacman while tracking installs in the SigmaOS solver DB. Supports install, remove, and search actions. Generates /etc/pacman.d/sigmaos.conf with core/extra mirrors if needed.
- [SigmaOS-checkupdates](https://github.com/AaryanSinghChauhan09/SigmaOS-checkupdates) — Check for available package updates without installing. Inspired by Arch Linux checkupdates from pacman-contrib.
