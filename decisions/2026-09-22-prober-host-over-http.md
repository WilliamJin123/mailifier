---
title: "One host with port 25 open serves probes over HTTP; callers use `RemoteProbe`"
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

The package's own server on a VPS (two RackNerd boxes behind Caddy). Bearer auth; `PROBE_MAX_IN_FLIGHT` (8), past it 429; `RemoteProbe` retries a 429 for ~1 min. Both `SmtpProbe` and `RemoteProbe` implement `MailboxProbe`, so the caller never knows which it has. `dist/mailifier.mjs` is the whole server in one file.

## When to switch

A cloud that opens port 25: run `SmtpProbe` in the caller.
