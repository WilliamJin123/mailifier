---
title: "Catch-all: a second `RCPT` to a random local part in the same conversation"
status: replaced
date: 2026-09-22
area: Runtime
replaces: []
replaced_by: [2026-09-25-catch-all-fresh-conversation]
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

Replaced 09-25: Microsoft 365 answers any second RCPT with 452 4.5.3, so the random probe never ran and every accepted mailbox read `valid`.
