# Sources

mailifier has no `designs/`. Its choices live in the README, the changelog and commit messages; wren's docs name why it exists and where it runs.

- README.md, CHANGELOG.md → [](2026-09-22-own-smtp-handshake.md) [](2026-09-22-prober-host-over-http.md) [](2026-09-22-port-25-canary.md) [](2026-09-22-local-stage-first.md) [](2026-09-22-four-verdicts.md) [](2026-09-22-catch-all-second-rcpt.md) [](2026-09-22-one-conversation-per-host.md) [](2026-09-22-injectable-edges-doh.md)
- git: d46fe89 → [](2026-09-25-catch-all-fresh-conversation.md)
- git: 0616bb3 → [](2026-09-22-one-conversation-per-host.md)
- git: 5ca0202, f1931e3, 4639f51 → [](2026-10-03-fleet-holds.md)
- git: d7b1eb1, 352523e → [](2026-10-03-starttls-upgrade.md)
- git: f873918 → [](2026-09-27-polyform-strict.md)
- wren: designs/2026-10-06-in-house-tools.md → [](2026-09-22-own-smtp-handshake.md)
- wren: docs/operations.md → [](2026-09-22-prober-host-over-http.md)
  - The VPS boxes, Caddy, DNS and PTR tickets: wren's deploy record.
- wren: designs/2026-11-30-username-probe.md
  - No card: it keeps the username prober off the VPS so probes do not share the SMTP IP (wren's choice).
