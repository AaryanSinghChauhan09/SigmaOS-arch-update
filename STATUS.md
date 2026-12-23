# SigmaOS-arch-update — Status, Connections & AI Agent Rules

> **Last Inspected:** 2026-12-17 · **License:** `GPL-3.0-or-later` · **Maturity:** `Stable`

## 1. Current Working Status

- **Description:** Update notifier and management. Check for and install system updates with desktop notifications. Inspired by Arch Linux arch-update.
- **Category / Domain:** `sigmaos` (Desktop Environment, Wayland, Display & Theming)
- **Primary Language:** `Shell` · **Source Files:** 1 (57 non-empty LOC) · **Dedicated Test Files:** 0
- **Rust Safety Guard (`#![forbid(unsafe_code)]`):** N/A

## 2. Connections

- **Provides:** system_service
- **Depends On:** `sigmaos-pacman`, `sigmaos-checkupdates`

## 3. AI Agent Rules & Competitor Parity

- Read `.agents/skills/sigmaos-arch-update-maintenance/SKILL.md` before making changes.
- **Comparable Open-Source OS Benchmarks:** Omarchy Hyprland UX, Sway/River, KDE Plasma, Linux Mint Cinnamon, GTK/Qt/Kvantum theming, greetd/SDDM.
- Follow SigmaOS engineering standards: no stubs, SigmaOS identity only, single `main` branch, zero hardcoded secrets, AAA + FIRST tests.

### Debian-Track Readiness (Debian/Mint-style stability)

1. **Backend dispatch** — this component is Arch-specific; on Debian
   trixie systems the equivalent flow is `unattended-upgrades`
   (enabled on the live image via the debian-extras overlay). Route
   through `SigmaOS-pm`/backend detection rather than assuming pacman.
2. **Notification parity** — keep user-facing update notifications
   consistent across tracks so the desktop UX does not fork.

<!-- sigmaos-whats-next:begin -->

## What's next

- **Declared maturity:** `Stable`
- **Next milestone:** Integration with sigmaos-update-system
- **Test evidence:** Shell script syntax validated
- Declared next milestone: Integration with sigmaos-update-system
- Regression-watch: keep parity audits green, respond to fleet issues, and document behavior changes in `wiki/`.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

<!-- sigmaos-whats-next:end -->
