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

Not recorded.

## Choice

The package's own server on a VPS (two RackNerd boxes behind Caddy). Bearer auth; `PROBE_MAX_IN_FLIGHT` (8), load shedding with 429 past it; `RemoteProbe` retries a 429 for ~1 min. `RemoteProbe` is a remote proxy for `SmtpProbe`: both implement `MailboxProbe`, so the caller never knows which it has. `dist/mailifier.mjs` is the whole server in one file.

## When to switch

A cloud that opens port 25: run `SmtpProbe` in the caller.
