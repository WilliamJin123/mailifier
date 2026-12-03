# mailifier timeline

<!-- timeline: made by record.mjs --write; do not edit -->

Each choice as problem → card, oldest first, by area. Indented: a later card that replaces or extends the one above. The why and the options are in each card; the front page is [ARCHITECTURE.md](ARCHITECTURE.md).

## Data

- **2026-09-22** Callers must tell an answer about the address from a failed conversation.
  → [Four verdicts: `valid`, `invalid`, `catch_all`, `risky`; only the first two are facts](decisions/2026-09-22-four-verdicts.md)

## Outside

- **2026-09-22** Probing fast enough for a list without looking like abuse to any one host.
  → [One SMTP conversation per MX host; lanes only for big fleets](decisions/2026-09-22-one-conversation-per-host.md)
- **2026-09-22** Email verification per address at list scale, at no per-check cost.
  → [Verify addresses with our own SMTP RCPT probe, not a paid verifier](decisions/2026-09-22-own-smtp-handshake.md)
- **2026-10-03** Probing a fleet that lists our IP renews the listing; probes queued behind a silent host each waited out 3 × 12 s timeouts.
  → [Fleet backoff: a day after a blocklist refusal, an hour after silence](decisions/2026-10-03-fleet-holds.md)
- **2026-10-03** Some servers refuse plain probes ("must issue a STARTTLS first").
  → [Opportunistic TLS when `EHLO` offers `STARTTLS`; certificates not checked](decisions/2026-10-03-starttls-upgrade.md)

## Run

- **2026-09-27** The code is public on npm; who may use it.
  → [License: PolyForm Strict 1.0.0 (was MIT)](decisions/2026-09-27-polyform-strict.md)

## Runtime

- **2026-09-22** A domain that accepts every address makes acceptance prove nothing.
  → [Catch-all probe: a second `RCPT` to a random address, same conversation](decisions/2026-09-22-catch-all-second-rcpt.md)
  - **2026-09-25** extends: Hosts that refuse a second `RCPT` hid catch-all domains.
    → [Catch-all probe: random address on a fresh conversation, cached a day](decisions/2026-09-25-catch-all-fresh-conversation.md)
- **2026-09-22** Tests with no sockets, and a server that runs in a container with no resolver.
  → [Dependency-injected network edges; DNS over HTTPS; one runtime dependency](decisions/2026-09-22-injectable-edges-doh.md)
- **2026-09-22** Most bad addresses fail without asking a mail server.
  → [Two-stage check: free local checks before any socket](decisions/2026-09-22-local-stage-first.md)
- **2026-09-22** A host whose port 25 closed would report every address as `risky`.
  → [Port-25 health check, TTL-cached, before every verdict: closed port answers 503](decisions/2026-09-22-port-25-canary.md)
- **2026-09-22** Most clouds block outbound port 25; AWS refused to open it on EC2.
  → [Prober host over HTTP: port 25 on one box, `RemoteProbe` callers](decisions/2026-09-22-prober-host-over-http.md)

<!-- /timeline -->
