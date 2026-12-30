---
id: HIVE-0020
title: "Placement Acknowledgment"
status: Proposed
version: 0.1
area: hivear
date: 2026-12-29
supersedes: none
license: CC-BY-4.0
---

# HiveAR Design Decision 20: Placement Acknowledgment

Domain input from Trisha Brown, Business Analyst and Project Manager, Collections Industry ([issue 44](https://github.com/OpenAR-Collective/platform-design/issues/44)).

## Decision

HiveAR will produce an acknowledgment of every placement for the client that sent it, built from what happened to each record and reconciled to the totals that the placement arrived with. The final acknowledgment is produced when every record has either become a debt or been rejected for good. A client that wants to hear sooner can receive a preliminary acknowledgment, which is marked as one. Each client's settings say what the acknowledgment contains, in which format, how it is delivered, and by when, and HiveAR records when each one was produced and delivered, so that an acknowledgment that is still owed can be seen before it is late.

## Why It Matters

The acknowledgment is the client's first record of what the agency holds. A record that was rejected without notice is worse than one that was never sent, because the client believes that somebody is working the debt. Later remittances, recalls, and inventory checks are all compared with what was acknowledged.

## What It Contains

Every acknowledgment has a summary:

- The name of the file or the number of the batch.
- When the file was received and when its processing finished.
- The number of records and the placed balance received.
- The number and the balance loaded.
- The number and the balance rejected.
- In a preliminary acknowledgment, the number and the balance still held.

The figures come from the tally of [HiveAR Design Decision 19](HIVE-0019-placement-balancing-and-reconciliation.md), so they add up to what the client sent.

A client can also have a line for each record. The standard line holds:

- The client's account number, or the other fields of the client's debt key.
- The agency's number for the debt, when there is one.
- The consumer's name.
- The placed balance.
- The current balance, with the date it was taken.
- What happened to the record: loaded, rejected, or held.
- The status of the debt, when there is one.
- The reason, when the record was rejected or is held.

The placed balance and the current balance both appear because they can differ by the time the acknowledgment is produced, for example when interest has accrued, and a client that sees only one of them asks about the other. The balance of each bucket can be added for a client that wants it.

### Reasons a Client Can Read

A reason on an acknowledgment comes from a reason code of [Wax Design Decision 20](../wax/WAX-0020-reason-code-registry.md). Each code that can reject or hold a record has wording for the client beside its wording for staff, and only the client's wording is sent. A comment that staff typed is never sent.

An acknowledgment says nothing about another client. It never shows that a consumer was already on file because of somebody else's placement, and no reason hints at it.

## Final and Preliminary

A permanent rejection settles a record. A record that is still held for a person is not settled, so the final acknowledgment waits for it. A placement with no held records gets its final acknowledgment as soon as it has loaded.

A preliminary acknowledgment is off unless the client's settings turn it on. It says plainly that it is preliminary, lists what is still held, and is followed by the final one. A later acknowledgment never replaces an earlier one in the record: HiveAR keeps each one as it was sent.

A rejection on a final acknowledgment is not reopened. When the client sends the debt again, it arrives in a new placement with an acknowledgment of its own.

## When It Is Due

The client's settings hold a deadline, counted from the receipt of the file, such as 24 hours. A list shows the acknowledgments that are still owed, the nearest deadline first, with the held records that each one waits for. Client services can then settle the records, send a preliminary acknowledgment, or tell the client why there is a delay. The people to be warned, and how long before the deadline, are settings of the client.

A client can waive the acknowledgment. HiveAR records the waiver, who agreed to it, and when. A creditor that works its own debts has no outside client, and it can waive the acknowledgment or use it for a handoff between departments.

> **Needs verification.** Some licensing rules for collection agencies may require a written acknowledgment of each placement unless the client waives it (needs verification by someone with compliance standing). Such a duty, its deadline, and its waiver are Compliance Pack content that this decision's settings respect, and the core states none of them.

## How It Is Sent

The standard acknowledgment works without any setup, as a report that a person can read and as a data file. A client with a specification of its own gets an export definition under [Shared Design Decision 6](../shared/SHARED-0006-file-interface-engine.md) that maps the same content to the client's layout, so no client needs its own program.

HiveAR records each acknowledgment when it is produced, and records its delivery with the time, the method, and the recipient. Until the platform can send files itself, a person delivers it and records that. The document holds consumers' personal data, so producing and opening it take a permission, and the agency sends it only by a secure method.

## What This Decision Does Not Specify

It does not design the client portal, where clients could read their acknowledgments, their inventory, and their balances themselves. The portal remains an open question in [OPEN-QUESTIONS.md](../../OPEN-QUESTIONS.md). It does not say how the platform transfers files to and from clients, and it does not define the statement that closes the purchase of a portfolio.

## Implementation Phasing

**HiveAR v1 (MVP):** The standard acknowledgment as a report and as a data file, with its summary and its lines. Final and preliminary acknowledgments. The client's settings, including the waiver. Client wording for the reason codes that reject or hold a record. The record of each acknowledgment and its delivery, and the list of those still owed with their deadlines. A client's own layout through an export definition.

**HiveAR v2:** Warnings sent before a deadline, as tasks and the job scheduler arrive, and deadlines counted in business days.

**HiveAR v3+:** Delivery through a client portal, as its open question resolves.

**Breaking change risk: LOW.** An acknowledgment is built from the import's own events and changes none of them.

## Implications For Contributors

A module or a pack that adds a reason for rejecting or holding a record supplies the client's wording with it.

No code sends a client a staff comment, or anything that reveals another client's placement.

No code marks an acknowledgment as final while a record of the placement is held.
