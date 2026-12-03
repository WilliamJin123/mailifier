---
title: "Catch-all probe: a second `RCPT` to a random address, same conversation"
status: current
date: 2026-09-22
area: Runtime
replaces: []
replaced_by: []
covers: [src/smtp.ts]
verified: 3949cc6
sources: [CHANGELOG.md]
---
## Problem

A domain that accepts every address makes acceptance prove nothing.

## Options

Not recorded.

## Choice

After the real `RCPT`, a second one to `wren-<hex>@domain`. Accepted: `catch_all`.

## When to switch

A host refuses the second `RCPT` (Microsoft 365: 452 4.5.3). Extended 09-25 by a fresh conversation for that case; this probe still runs first.
