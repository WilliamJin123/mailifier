---
title: "Catch-all: the random address alone on a fresh conversation, cached per domain for a day"
status: current
date: 2026-09-25
area: Runtime
replaces: [2026-09-22-catch-all-second-rcpt]
replaced_by: []
covers: [src/smtp.ts]
verified: 3949cc6
sources: [git: d46fe89]
---
## Problem

Hosts that refuse a second `RCPT` hid catch-all domains.

## Options

Not recorded.

## Choice

The second `RCPT` still runs; when it gives no answer, `askRandomAlone` opens a new conversation for the random address. `CatchAllMemory` keeps the answer per domain (1-day TTL). Both fail: `risky` / `catch_all_unknown` ([how](../how-it-works/rcpt-verdicts.md)).

## When to switch

Not recorded.
