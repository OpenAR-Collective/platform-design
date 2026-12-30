---
id: HIVE-0018
title: "Debt Identification and Re-Placement"
status: Proposed
version: 0.3
area: hivear
date: 2026-12-29
supersedes: none
license: CC-BY-4.0
---

# HiveAR Design Decision 18: Debt Identification and Re-Placement

Domain input from Trisha Brown, Business Analyst and Project Manager, Collections Industry ([issue 43](https://github.com/OpenAR-Collective/platform-design/issues/43)).

## Decision

HiveAR will identify a debt by a debt key, a combination of fields that the agency chooses for each client when the client is set up, such as the client's account number together with the date of service. Every file and every interface that names one of the client's debts uses the same key, whether it places, updates, pays, adjusts, recalls, or reconciles. A placement is checked against its own file and against the debts on file before any of its debts goes live. A record whose identity is in doubt is held for a person to resolve while the rest of the file goes ahead. A debt that comes back after it was closed is a new debt that is related to the earlier one, and the earlier one is never reopened to receive it. When a later record matches several placements of one debt, the open placement comes first, and a setting of the client says what happens when only closed ones remain.

## Why the Debt Needs Its Own Key

A duplicate that slips through becomes a second live debt: the consumer is contacted twice, and the inventory, the fees, and any reporting count the debt twice. A record matched to the wrong debt pays, changes, or recalls something the client never meant. Both are far cheaper to stop at the load than to untangle afterward.

Whether two records are the same debt is a different question from whether they concern the same person. One person can owe a client several real debts, and two people can owe one. [HiveAR Design Decision 2](HIVE-0002-entity-matching-golden-record-and-locale-aware-identity-resolution.md) answers the question about people, this decision answers the question about debts, and neither uses the other's answer as proof.

## The Debt Key

> **DEBT KEY**
>
> **Fields**: one or more of the typed identifiers of [HiveAR Design Decision 4](HIVE-0004-debt-groups.md) and of the debt's own fields, such as an account number, a claim number, or a date of service. The client itself is always part of the key, so two clients can use the same number.
>
> **Comparison**: how each field is brought to one form before it is compared, such as whether leading zeros, spaces, or letter case count.
>
> **Scope**: one client. A key shared by a group of related clients waits for the client hierarchy that HiveAR Design Decision 4 leaves to later work.

A client has no default key. Choosing one is part of setting the client up, and a placement for a client without a key cannot be approved.

A blank never matches. A record that lacks a value for any field of the key cannot be identified, so it is held, and it is never taken to be the same as another record that lacks the same value.

The platform never changes a client's number to make it unique, such as by adding a counter to the end, because the client would not recognize the result in a later file or a report. Each debt has an identifier of the platform's own beside the client's.

### Changing the Key

A client sometimes turns out to need another field after several placements. Before a new key takes effect, HiveAR tests it against the client's debts on file, lists the debts that would share a key under it and the debts that have no value for a new field, and refuses the change while any two open debts would share a key. The debts without a value are completed with the client's help, and until then a record that could mean one of them is held. The change is an event that records who made it and why, and the agency agrees on it with the client, because both sides have to identify debts in the same way.

## The Check at Placement

The check runs while a placement is staged under [Shared Design Decision 6](../shared/SHARED-0006-file-interface-engine.md), against the file itself and against the client's debts on file, and gives each record one of these findings:

> **NEW**: no other record in the file and no debt on file has the key. The record goes ahead.
>
> **REPEATED IN THE FILE**: two or more records in the file have the same key. All of them are held, and the platform does not pick one.
>
> **ALREADY OPEN**: an open debt has the key. The record is held.
>
> **PLACED BEFORE**: only closed debts have the key. The record goes ahead as a re-placement, which a later section describes.
>
> **NOT IDENTIFIABLE**: a field of the key is blank. The record is held.

A debt that is created outside a file, by a person on a screen or through the API, goes through the same check, and a finding that would hold a record refuses the command and says why.

## Held Records

A held record stays in staging, as Shared Design Decision 6 describes. It is not a debt, so nobody is contacted about it and it counts in no inventory. The other records in the file go ahead once the file is approved, so one doubtful record does not keep the client's other debts waiting. A finding about the file as a whole, such as control totals that do not match, still stops the whole file.

The balancing gate counts every record in the file, the held ones included, and the import always shows how its applied, held, and rejected records add up to the file's totals.

A person with the permission to do so resolves each held record in one of these ways, and the resolution records who decided, when, and why:

> **ACCEPT ONE**: one of the repeated records is right. It goes ahead and the others are rejected.
>
> **CORRECT**: the identifying values are corrected after checking with the client.
>
> **CHANGE THE KEY**: the client's key is not enough to tell its debts apart, so the key is changed as described above.
>
> **TREAT AS AN UPDATE**: the record concerns the open debt that it matched, and its differences are staged as changes to that debt.
>
> **REJECT**: the record, or every copy of it, is refused, and the agency waits for corrected data.

A record that is released is checked again first, because the debts on file may have changed while it waited. It then goes ahead without the client's file being split, renamed, or loaded again. An import stays unfinished while any of its records is held, and a list shows the held records by client and by age.

## A Debt That Comes Back

A client may recall a debt and place it again months later. The second placement is a new debt with its own balance, dates, and history, and it is related to the earlier one as its next placement, the relationship that the design calls Debt Lineage. The earlier debt stays closed and keeps its payments, notes, and activity exactly as they were. The placements of one debt are never open at the same time.

The new debt goes to the same person under HiveAR Design Decision 2, where the client permits it, and the collector sees the earlier placements and their history without searching for them. What belongs to the person, such as a request not to be contacted or an attorney who represents the person, applies to the new debt from the moment it exists.

What belonged to the earlier debt alone is a harder question. Which of those facts must follow, and which must not, is an open question in [OPEN-QUESTIONS.md](../../OPEN-QUESTIONS.md). [HiveAR Design Decision 24](HIVE-0024-facts-that-travel-with-a-debt.md) defines the set of facts that can travel and how they are received. Until it is answered, a re-placed record is held for a person to look at when its earlier placement had an open dispute, a request about contact that was limited to that debt, or a representative recorded for that debt alone. Every other re-placement goes ahead.

## Matching Later Records

An update, a payment, an adjustment, a recall, or a line of a reconciliation file finds its debt by the client's key:

> **ONE DEBT**: the record goes ahead.
>
> **NO DEBT**: the record is held. It is never dropped without a trace, and it never creates a debt.
>
> **SEVERAL PLACEMENTS, ONE OPEN**: the record goes to the open one.
>
> **ONLY CLOSED PLACEMENTS**: the client's setting decides.

The setting for closed placements belongs to the client and is made for each kind of record. It either holds the record for a person or lets it reach the most recently closed placement when that placement closed within a number of days that the agency sets. The default is to hold. A payment, for example, may be allowed to post to a debt that closed within the last 30 days and be held after that. A payment that the setting lets through posts to that closed debt under [HiveAR Design Decision 7](HIVE-0007-payment-application-and-waterfall.md), and the debt stays closed unless a person reopens it. Whether the payment earns a commission is a term of the client's contract under [HiveAR Design Decision 8](HIVE-0008-client-billing-invoicing-and-statements.md).

A held payment differs from other held records, because the money may already be in the bank. The list of held records shows payments first and shows their total. Where that money stands in the books until the payment is resolved is part of the open question on credit balances.

## Clients That Send One Full File

Some clients send a full list of their debts each time instead of separate files. HiveAR can compare such a file with the client's open debts by the debt key and stage what the comparison finds:

> **ADD**: no open debt has the key, so the record is a placement, or a re-placement when a closed debt has it.
>
> **UPDATE**: an open debt has the key and other values differ.
>
> **RETURN**: an open debt is missing from the file.
>
> **NO CHANGE**: the record and the debt agree.

An incomplete file would look like a mass recall. HiveAR therefore compares each full file with the last one that was accepted and holds the whole file when the number or the amount of adds, updates, or returns passes a limit that the agency sets for the client. A person checks with the client and then releases or cancels the file. Canceling it changes no debt, and the last accepted file remains the one that the next file is compared with. A client's first full file has nothing to be compared with, so it always waits for a person. An import that is approved automatically still stops at these limits.

## What This Decision Does Not Specify

It does not say how people are matched, which HiveAR Design Decision 2 decides. It does not look for debts that resemble each other under different keys, such as the same person, amount, and date under two account numbers, and it does not match one client's debt with another client's. What a recall stops and how a whole placement is undone after it has loaded are separate open questions. Shared Design Decision 6 defines the states through which a file passes, [HiveAR Design Decision 19](HIVE-0019-placement-balancing-and-reconciliation.md) says how a placement balances, and [HiveAR Design Decision 20](HIVE-0020-placement-acknowledgment.md) says what a client is told about its records.

Some jurisdictions or client contracts may allow only one collector for a debt at a time or may require an earlier referral to be canceled first (needs verification by someone with compliance standing). Such a rule is Compliance Pack content or a term of the contract, and the check does not assume it.

## Implementation Phasing

**HiveAR v1 (MVP):** The debt key for each client, with its test before a change. The check at placement and on every other way to create a debt. Held records with their resolutions, their list, and their totals. A re-placement as a new debt related to the earlier one. The matching of separate files for placements, updates, payments, adjustments, recalls, and reconciliation, with the client's setting for closed placements.

**HiveAR v2:** The full inventory file with its limits. The rest of Debt Lineage, as its open question resolves.

**HiveAR v3+:** A key shared by a group of related clients, as the client hierarchy arrives.

**Breaking change risk: MEDIUM.** The key must exist before the first live placement. An inventory that was loaded without one has to be researched and corrected debt by debt.

## Implications For Contributors

No code matches a debt by an account number alone, or by any fields other than the client's debt key.

An import, a Vendor Integration Module, or a portal that names a client's debt finds it through the key and holds or refuses what it cannot find. It never picks the nearest candidate.

No code treats two blank values as equal.

No code changes a client's identifier to make it unique.

No code reopens a closed debt because it was placed again.
