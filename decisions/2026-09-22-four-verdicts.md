---
title: "Four verdicts: `valid`, `invalid`, `catch_all`, `risky`; only the first two are facts"
status: current
date: 2026-09-22
area: Data
replaces: []
replaced_by: []
covers: [src/verdict.ts, src/smtp.ts]
verified: 3949cc6
sources: [README.md, CHANGELOG.md]
---
## Problem

Callers must tell an answer about the address from a failed conversation.

## Options

Not recorded.

## Choice

`risky` is about the conversation (greylist, refused connection, policy block): retry later. Each verdict carries a one-word `reason` (`accepted`, `rejected`, `disabled`, `catch_all`, `catch_all_unknown`, `greylisted`, `blocked`, `no_ptr`, `tls_required`, `unreachable`, `no_mx`, `dns_error`) and the transcript. Trust and cost are caller policy, not on the interface ([how](../how-it-works/rcpt-verdicts.md)).

## When to switch

Not recorded.
