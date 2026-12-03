---
title: "Two-stage check: free local checks before any socket"
status: current
date: 2026-09-22
area: Runtime
replaces: []
replaced_by: []
covers: [src/local.ts, src/address.ts, src/dns.ts]
verified: 3949cc6
sources: [README.md, CHANGELOG.md]
---
## Problem

Most bad addresses fail without asking a mail server.

## Options

- A: two stages: free local checks (syntax, typosquats, disposable, MX, null MX) before any socket (picked).
- B: probe every address: one path, but socket time and reputation spent on addresses that fail for free.
- C: a paid verification API (ZeroBounce, NeverBounce): no port 25 to run, but per-address cost and data leaves us.

Backfilled 12-03 from the card's own constraints; the design docs kept no comparison.

## Choice

`LocalChecker`: syntax, typosquats, disposable providers, MX routing, null MX, A/AAAA fallback. No sockets. Stage 2 (`SmtpProbe`) runs only on a pass.

## When to switch

Not recorded.
