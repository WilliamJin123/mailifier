---
title: "Reading a verdict from the RCPT reply: reply classes, enhanced codes, the catch-all probe"
covers: [src/smtp.ts]
verified: 3949cc6
---
## In one line

The first MX that will talk decides. A 2xx to the real address is `valid` only if a random address at the same domain is refused; a 5xx is `invalid` when its enhanced code says the mailbox is bad (5.1.x) or disabled (5.2.1), or its text is a known no-such-user phrase. Everything else is `risky`, with a reason.

## The pattern

SMTP callout (recipient verification), as paid verifiers run it: reply class (RFC 5321) plus enhanced status codes (RFC 3463) to tell "no such user" from "no to you".

## How it works here

1. **MX order.** DoH lookup; up to 3 MX hosts, by preference. A null MX (`0 .`) means no mail: `invalid` / `no_mx`, no connection.
2. **Skip on refusal.** An MX that refuses us before `RCPT` (policy 5xx at `EHLO` or `MAIL FROM`) or does not connect is skipped for the next. All skipped: `risky` with the reason.
3. **Real `RCPT`.** Then a second `RCPT` to `wren-<hex>@domain` in the same conversation.
4. **No answer to the random one** (Microsoft 365 gives 452 4.5.3 to any second `RCPT`): use the domain's cached answer, else `askRandomAlone` on a fresh conversation. Cache per domain, 1 day.
5. **Read.**
   - 2xx and random refused: `valid`. 2xx and random accepted: `catch_all`. Random unknown: `risky` / `catch_all_unknown`.
   - 5xx with 5.1.x or "no such user" text: `invalid` / `rejected`. 5.2.1: `invalid` / `disabled`.
   - Any other reply: `risky`. Reasons: `no_ptr` (missing reverse DNS), `tls_required`, `greylisted` (a 4xx that is not a standing refusal), `blocked` (policy, including Microsoft's 4.4.4 tenant refusal), `unreachable`, `dns_error`.
6. **Reputation list.** A refusal naming Proofpoint, Sender Score, Spamhaus, Barracuda and the like holds the MX's fleet for a day: queued probes answer `risky` / `blocked` without dialing.

## Edge cases

- **Policy 5xx (5.7.x, 554, 552)** speaks about us or the box, not the address: never `invalid`.
- **MX names that do not resolve** (every dial `ENOTFOUND` or `ENODATA`): `dns_error`, so callers wait a week, not an hour.
- **TLS:** a failed STARTTLS handshake retries the same host in plain text.

## Used by

<!-- used-by: made by record.mjs --write; do not edit -->
- [Four verdicts: `valid`, `invalid`, `catch_all`, `risky`; only the first two are facts](../decisions/2026-09-22-four-verdicts.md)
- [Catch-all probe: random address on a fresh conversation, cached a day](../decisions/2026-09-25-catch-all-fresh-conversation.md)
<!-- /used-by -->
