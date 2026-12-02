---
title: "Opportunistic TLS when `EHLO` offers `STARTTLS`; certificates not checked"
status: current
date: 2026-10-03
area: Outside
replaces: []
replaced_by: []
covers: [src/smtp.ts]
verified: 3949cc6
sources: [git: d7b1eb1, git: 352523e]
---
## Problem

Some servers refuse plain probes ("must issue a STARTTLS first").

## Options

Not recorded.

## Choice

Upgrade whenever offered, greet again inside TLS, as MTAs do with each other. A failed handshake retries the host in plain text; a refused STARTTLS carries on plain. `startTls: false` opts out. A missing PTR reads `no_ptr`, not a greylist.

## When to switch

Not recorded.
