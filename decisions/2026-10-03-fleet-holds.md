---
title: "Back off by fleet: a day after a reputation-list refusal, an hour after a silent host"
status: current
date: 2026-10-03
area: Outside
replaces: []
replaced_by: []
covers: [src/smtp.ts]
verified: 3949cc6
sources: [git: 5ca0202, git: f1931e3, git: 4639f51]
---
## Problem

Probing a fleet that lists our IP renews the listing; probes queued behind a silent host each waited out 3 × 12 s timeouts.

## Options

Not recorded.

## Choice

Fleet = the MX's registrable domain by the public suffix list (`fleetOf`, tldts, 10-06). A refusal naming a reputation list holds the fleet for a day (`listedHoldMs`); queued probes answer `risky` / `blocked` without a connection. A host where no MX name connects is held an hour (`silentHoldMs`); a client waiting past 60 s throws `RemoteProbeTimeout`.

## When to switch

Not recorded.
