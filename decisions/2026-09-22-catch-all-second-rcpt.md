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

- A: a second `RCPT` to a random address in the same SMTP conversation (picked): one connection, the standard catch-all test.
- B: a separate conversation for the random address: works where a host refuses a second `RCPT`, but a second connect per domain (added on 09-25 as the fallback).
- C: a list of known catch-all domains: no probe, but stale and partial.

Backfilled 12-03 from the card's own constraints; the design docs kept no comparison.

## Choice

After the real `RCPT`, a second one to `wren-<hex>@domain`. Accepted: `catch_all`.

## When to switch

A host refuses the second `RCPT` (Microsoft 365: 452 4.5.3). Extended 09-25 by a fresh conversation for that case; this probe still runs first.
