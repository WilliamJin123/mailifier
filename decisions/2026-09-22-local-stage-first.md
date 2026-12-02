---
title: "Two stages: a free local check (syntax, typos, disposable, MX) before any socket"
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

Not recorded.

## Choice

`LocalChecker`: syntax, typosquats, disposable providers, MX routing, null MX, A/AAAA fallback. No sockets. Stage 2 (`SmtpProbe`) runs only on a pass.

## When to switch

Not recorded.
