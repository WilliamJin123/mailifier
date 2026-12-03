---
title: "Catch-all probe: random address on a fresh conversation, cached a day"
status: current
date: 2026-09-25
area: Runtime
replaces: []
extends: [2026-09-22-catch-all-second-rcpt]
replaced_by: []
covers: [src/smtp.ts]
verified: 3949cc6
sources: [git: d46fe89]
---
## Problem

Hosts that refuse a second `RCPT` hid catch-all domains.

## Options

- A: the random address on a fresh conversation when the second `RCPT` gets no answer, cached a day per domain (picked).
- B: mark such domains `catch_all_unknown` with no second try: fewer connects, but catch-alls stay hidden.
- C: send a real message and watch for a bounce: definitive, but a send to a stranger, slow, and it burns reputation.

Backfilled 12-03 from the card's own constraints; the design docs kept no comparison.

## Choice

The second `RCPT` still runs; when it gives no answer, `askRandomAlone` opens a new conversation for the random address. `CatchAllMemory` is a TTL cache (1 day) of the answer per domain. Both fail: `risky` / `catch_all_unknown` ([how](../how-it-works/rcpt-verdicts.md)).

## When to switch

Not recorded.
