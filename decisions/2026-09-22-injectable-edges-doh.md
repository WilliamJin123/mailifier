---
title: "Dependency-injected network edges; DNS over HTTPS; one runtime dependency"
status: current
date: 2026-09-22
area: Runtime
replaces: []
replaced_by: []
covers: [src/dns.ts, src/smtp.ts]
verified: 3949cc6
sources: [README.md, CHANGELOG.md]
---
## Problem

Tests with no sockets, and a server that runs in a container with no resolver.

## Options

Not recorded.

## Choice

`dial`, `resolver`, `fetch` and `sleep` are injected; tests script a `Conversation`. DNS goes to Cloudflare's DoH endpoint. Zero dependencies at 0.1.0; tldts (public suffix list) since 0.3.9, carried inside the bundle.

## When to switch

Not recorded.
