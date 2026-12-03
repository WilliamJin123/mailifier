---
title: "Prober host over HTTP: port 25 on one box, `RemoteProbe` callers"
status: current
date: 2026-09-22
area: Runtime
replaces: []
replaced_by: []
covers: [src/server.ts, src/client.ts, src/main.ts]
verified: 3949cc6
sources: [README.md, wren: docs/operations.md]
---
## Problem

Most clouds block outbound port 25; AWS refused to open it on EC2.

## Options

- A: the prober on a VPS with port 25 open, behind HTTP with a bearer; `RemoteProbe` is a remote proxy with the same interface (picked): callers never know which they hold.
- B: probe from AWS: one cloud, but AWS refused to open port 25.
- C: a paid SMTP verification API: no box to run, but per-address cost and data leaves us.

Backfilled 12-03 from the card's own constraints; the design docs kept no comparison.

## Choice

The package's own server on a VPS (two RackNerd boxes behind Caddy). Bearer auth; `PROBE_MAX_IN_FLIGHT` (8), load shedding with 429 past it; `RemoteProbe` retries a 429 for ~1 min. `RemoteProbe` is a remote proxy for `SmtpProbe`: both implement `MailboxProbe`, so the caller never knows which it has. `dist/mailifier.mjs` is the whole server in one file.

## When to switch

A cloud that opens port 25: run `SmtpProbe` in the caller.
