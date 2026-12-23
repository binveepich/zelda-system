---
id: "0008"
title: "Define the password-derived ZBAK1 AES-256-GCM encrypted backup format"
status: "accepted"
date: "2026-12-24"
decision-makers:
  responsible: "Backup & Security"
  accountable: "Project Owner"
  consulted: "Web Platform"
  informed: "Operators & AI Contributors"
tags: ["backup", "cryptography", "security"]
---

# ADR-0008: Password-Derived `ZBAK1` (`AES-256-GCM`) Backup Format

## Context and Problem Statement
Operators need portable backups of account configs, sparse overrides, and state snapshots without storing plaintext tokens, proxy credentials, or API keys on external drives or cloud storage.

## Decision Drivers
- Strong authenticated encryption using standard, audited cryptographic primitives.
- Password-only ergonomics (no separate keyfile management burden for operators).
- Header integrity protection and fail-closed atomic extraction.

## Considered Options
1. Custom versioned envelope `ZBAK1` (`PBKDF2-HMAC-SHA256` 200,000 iterations + `AES-256-GCM` with header AAD).
2. Plain unencrypted ZIP archives.
3. Legacy symmetric-password ZIP (ZipCrypto).

## Decision Outcome
Chosen option: **Option 1 — `ZBAK1` (`AES-256-GCM`)**. Uses a fixed 33-byte header (`MAGIC "ZBAK1" | 16B salt | 12B nonce`) passed as GCM `associated_data`, appends a 16-byte authentication tag, and writes encrypted/decrypted output via temp-file + `fsync` + `os.replace`. Wrong passwords or single-bit tampering raise `DecryptError` without writing partial files.

### Positive Consequences
- Modern authenticated encryption with header tamper protection.
- Versioned magic prefix enables future format evolution (`ZBAK2`).
- Zero plaintext residue on failed decryption.

### Negative Consequences / Trade-offs
- Lost backup passwords render archives permanently unrecoverable (intentional security property).
- `PBKDF2` iteration count (`200,000`) adds a brief CPU pause during export/import.

## Rejected Options
- **Plain ZIP**: Exposes live secrets immediately if leaked.
- **Legacy ZipCrypto**: Cryptographically broken and unauthenticated.
