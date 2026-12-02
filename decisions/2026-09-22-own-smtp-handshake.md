---
title: "Verify addresses with our own SMTP RCPT probe, not a paid verifier"
status: current
date: 2026-09-22
area: Outside
replaces: []
replaced_by: []
covers: [src/smtp.ts]
verified: 3949cc6
sources: [README.md, CHANGELOG.md, wren: designs/2026-10-06-in-house-tools.md]
---
## Problem

Email verification per address at list scale, at no per-check cost.

## Options

- Paid verifiers (ZeroBounce, NeverBounce): per-check cost, a vendor in the path.
- Our own handshake, the one those services run. (picked)

## Choice

MX lookup → port 25 → `EHLO` → `STARTTLS` when offered → `MAIL FROM` → `RCPT TO` → `QUIT`. The `RCPT` reply is the verdict. No `DATA`, so nothing is delivered. Extracted from wren into its own npm package.

## When to switch

Port 25 reputation costs more than a paid verifier.
