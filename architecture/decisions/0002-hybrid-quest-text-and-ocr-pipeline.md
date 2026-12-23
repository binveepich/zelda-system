---
id: "0002"
title: "Adopt hybrid Component V2 text and disk-staged two-pass OCR for quests and checklists"
status: "accepted"
date: "2026-12-24"
decision-makers:
  responsible: "Quest Engine"
  accountable: "Project Owner"
  consulted: "Core Architecture"
  informed: "Operators & AI Contributors"
tags: ["quest", "ocr", "component-v2"]
---

# ADR-0002: Hybrid Component V2 Text and Disk-Staged Two-Pass OCR

## Context and Problem Statement
OwO renders `owo quest` and `owo cl` (`Quests`, `Daily`, `Weekly`) boards inconsistently across accounts: some receive structured Component V2 multiline text containing progress bars (`▰`/`▱`), while others receive PNG card images hosted on Discord's expiring CDN. Relying exclusively on one path causes blind sweeps, missed claims, or accidental rerolls.

## Decision Drivers
- Support both text-based and PNG-based boards seamlessly per account/tab.
- Prevent CDN HTTP `404` failures caused by switching tabs before downloading images.
- Keep temporary disk usage bounded and prevent real-IP leaks during image fetches.
- Degrade cleanly when Tesseract OCR is absent.

## Considered Options
1. Hybrid auto-detect (`v2_text` first, disk-staged 2-pass OCR fallback).
2. OCR-only pipeline for all accounts.
3. Text/Component V2 parser only (skip image boards).

## Decision Outcome
Chosen option: **Option 1 — Hybrid auto-detect (`v2_text` ↔ disk-staged two-pass OCR)**, fetching PNG bytes over the account's dedicated proxy *before* switching tabs, upscaling `3x`, running Pass 1 (`--psm 4` for quest descriptions/rewards) and Pass 2 (`--psm 11` for right-aligned `x/y` progress counters), and deleting the staged PNG immediately afterward.

### Positive Consequences
- Accurate extraction of duplicate-kind slots, Cowoncy/Seal rewards, and exact completion counts across both board formats.
- Clean fallback to `v2_text` on nodes without Tesseract.
- Zero persistent image clutter and zero real-IP leak on CDN downloads.

### Negative Consequences / Trade-offs
- Two-pass OCR incurs transient CPU spikes, requiring offloading off the gateway event loop.
- Sensitive to extreme upstream visual redesigns of PNG cards.

## Rejected Options
- **OCR-only**: Wastes CPU on text boards and introduces unnecessary OCR errors when exact structured text exists.
- **Text-only**: Completely blind on PNG-card accounts.
