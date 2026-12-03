# mailifier architecture

An npm package and a small server that ask a mail server whether an address exists, over SMTP, without sending mail. wren calls it through its `EmailVerifier` port.

- **Library:** `LocalChecker` (no sockets) and `SmtpProbe` (the handshake).
- **Server:** `npx mailifier` on a host with port 25 open; callers use `RemoteProbe` over HTTPS.
- **Prod:** two RackNerd VPS boxes behind Caddy (deploy lives in wren).

Each card in `decisions/` is one hard-to-change choice (an ADR). This page is the Q&A index; each answer links the current card.

<!-- sets: architecture-record-questions -->

## Runtime

- **AQ-1 Topology** One stateless HTTP server per prober host; callers hold a `MailboxProbe` that is local or remote [host](decisions/2026-09-22-prober-host-over-http.md). Local checks run first [stages](decisions/2026-09-22-local-stage-first.md).
- **AQ-2 Ownership and dependencies** Owns the handshake and the verdicts; knows no caller. One runtime dependency, tldts [edges](decisions/2026-09-22-injectable-edges-doh.md).
- **AQ-3 Invariants** No `DATA`: nothing is ever sent [handshake](decisions/2026-09-22-own-smtp-handshake.md). A closed port 25 is a 503, never a verdict [canary](decisions/2026-09-22-port-25-canary.md). Only `valid` and `invalid` are facts [verdicts](decisions/2026-09-22-four-verdicts.md).
- **AQ-4 Durable execution** N/A: one request, one probe, no state kept past memory.
- **AQ-5 Queues and claims** In memory: one queue per MX host; lanes for big fleets [per host](decisions/2026-09-22-one-conversation-per-host.md).
- **AQ-6 Ordering and mutual exclusion** One conversation per MX host at a time, a 1.5 s gap [per host](decisions/2026-09-22-one-conversation-per-host.md).
- **AQ-7 Leases and dead-worker recovery** N/A: no workers. A silent host is held an hour; a client past 60 s throws `RemoteProbeTimeout` [holds](decisions/2026-10-03-fleet-holds.md).
- **AQ-8 Dead letters** N/A: `risky` carries the reason; the caller decides when to retry [verdicts](decisions/2026-09-22-four-verdicts.md).
- **AQ-9 Idempotent retries** A probe sends no mail, so a retry is safe. `RemoteProbe` retries a 429 for about a minute [host](decisions/2026-09-22-prober-host-over-http.md).

## Data

- **AQ-10 Store of record** None. In memory only: catch-all answers per domain for a day ([how](how-it-works/rcpt-verdicts.md)) [catch-all](decisions/2026-09-25-catch-all-fresh-conversation.md), fleet holds [holds](decisions/2026-10-03-fleet-holds.md). Callers store verdicts.
- **AQ-11 Tenant isolation** N/A: one bearer token per server; no tenant data.
- **AQ-12 Format changes** `Verdict` = `result`, a one-word `reason`, the transcript; versioned by semver on npm [verdicts](decisions/2026-09-22-four-verdicts.md).

- **AQ-20 Partitioning** Work by MX host: one queue each, lanes for big fleets [per host](decisions/2026-09-22-one-conversation-per-host.md). No stored data to split.

## Outside

- **AQ-13 Outside services** Mail servers on port 25, with STARTTLS when offered [TLS](decisions/2026-10-03-starttls-upgrade.md); Cloudflare DoH [edges](decisions/2026-09-22-injectable-edges-doh.md). Catch-all test: a random `RCPT` [probe](decisions/2026-09-22-catch-all-second-rcpt.md), a fresh conversation if refused [retry](decisions/2026-09-25-catch-all-fresh-conversation.md).
- **AQ-14 Caps** 8 calls in flight, then 429 [host](decisions/2026-09-22-prober-host-over-http.md). Per MX: one at a time, a gap, 3 MX hosts an address [per host](decisions/2026-09-22-one-conversation-per-host.md). A listed fleet: a day off [holds](decisions/2026-10-03-fleet-holds.md).
- **AQ-15 Secrets** `PROBE_TOKEN` (bearer) on the server; wren keeps it in SSM [host](decisions/2026-09-22-prober-host-over-http.md).
- **AQ-16 Human approval** N/A: no step waits on a person.

## Run and change

- **AQ-17 Release** npm on a `v*` tag by trusted publishing; the package ships a one-file server bundle [host](decisions/2026-09-22-prober-host-over-http.md). PolyForm Strict [license](decisions/2026-09-27-polyform-strict.md).
- **AQ-18 Settings** `PROBE_TOKEN` and `PROBE_HELO` (required), `PROBE_PORT` (2525), `PROBE_MAX_IN_FLIGHT`, `PROBE_HOST_GAP_MS`, `PROBE_BIG_HOST_LANES`, `PROBE_CANARY_HOST` [host](decisions/2026-09-22-prober-host-over-http.md).
- **AQ-19 Observability** `GET /healthz` → `{ok, in_flight, port_25}` [canary](decisions/2026-09-22-port-25-canary.md). Each verdict keeps its SMTP transcript [verdicts](decisions/2026-09-22-four-verdicts.md).

## How it works

The mechanisms the cards name, explained step by step.

<!-- notes: made by record.mjs --write; do not edit -->

- [Reading a verdict from the RCPT reply: reply classes, enhanced codes, the catch-all probe](how-it-works/rcpt-verdicts.md): The first MX that will talk decides. A 2xx to the real address is `valid` only if a random address at the same domain is refused; a 5xx is `invalid` when its enhanced code says the mailbox is bad (5.1.x) or disabled (5.2.1), or its text is a known no-such-user phrase. Everything else is `risky`, with a reason.

<!-- /notes -->

## Timeline

<!-- timeline: made by record.mjs --write; do not edit -->

Every choice as problem → card: [TIMELINE.md](TIMELINE.md).

<!-- /timeline -->
