---
title: "One conversation per MX host with a gap; parallel lanes only for big shared fleets"
status: current
date: 2026-09-22
area: Outside
replaces: []
replaced_by: []
covers: [src/smtp.ts, src/main.ts]
verified: 3949cc6
sources: [README.md, git: 0616bb3]
---
## Problem

Probing fast enough for a list without looking like abuse to any one host.

## Options

Not recorded.

## Choice

Per MX host: one conversation at a time, `PROBE_HOST_GAP_MS` (1.5 s) between. At most 3 MX hosts per address. Google, Microsoft, Proofpoint and Mimecast front thousands of domains under one host name, so `PROBE_BIG_HOST_LANES` (09-25) gives them N lanes, each with its own gap.

## When to switch

Not recorded.
