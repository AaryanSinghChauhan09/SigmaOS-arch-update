# SigmaOS-arch-update — Status, Connections & AI Agent Rules

> **Last Inspected:** 2026-12-17 · **License:** `GPL-3.0-or-later` · **Maturity:** `Stable`

## 1. Current Working Status

- **Description:** Update notifier and management. Check for and install system updates with desktop notifications. Inspired by Arch Linux arch-update.
- **Category / Domain:** `sigmaos` (Desktop Environment, Wayland, Display & Theming)
- **Primary Language:** `Shell` · **Source Files:** 1 (57 non-empty LOC) · **Dedicated Test Files:** 0
- **Rust Safety Guard (`#![forbid(unsafe_code)]`):** N/A

## 2. Connections

- **Provides:** `system_service`
- **Depends On:** `sigmaos-pacman`, `sigmaos-checkupdates`

## 3. AI Agent Rules & Competitor Parity

- Read `.agents/skills/sigmaos-arch-update-maintenance/SKILL.md` before making changes.
- **Comparable Open-Source OS Benchmarks:** Omarchy Hyprland UX, Sway/River, KDE Plasma, Linux Mint Cinnamon, GTK/Qt/Kvantum theming, greetd/SDDM.
- Follow SigmaOS engineering standards: no stubs, SigmaOS identity only, single `main` branch, zero hardcoded secrets, AAA + FIRST tests.
