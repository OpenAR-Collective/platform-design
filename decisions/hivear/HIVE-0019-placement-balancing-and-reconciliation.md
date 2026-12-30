---
id: HIVE-0019
title: "Placement Balancing and Reconciliation"
status: Proposed
version: 0.1
area: hivear
date: 2026-12-29
supersedes: none
license: CC-BY-4.0
---

# HiveAR Design Decision 19: Placement Balancing and Reconciliation

Domain input from Trisha Brown, Business Analyst and Project Manager, Collections Industry ([issue 53](https://github.com/OpenAR-Collective/platform-design/issues/53) and [issue 54](https://github.com/OpenAR-Collective/platform-design/issues/54)).

## Decision

HiveAR will account for every record and every amount in a placement, by balance bucket as well as in total, before the placement loads and again after it has loaded. The totals that a placement arrived with never change, and records that are held or rejected are counted against them instead of being taken out of them. No difference is small enough to ignore: an unexplained difference stops the placement, and one that a supervisor lets through stays on a list until somebody explains it. A placement that passes every check loads without a person approving it once its client has sent enough clean files, four unless the agency chooses another number. A batch of debts keyed by hand declares its totals first and balances in the same way.

## Why a Net Total Is Not Enough

A file can agree on its net total while the principal, interest, and fees inside it are wrong. Those parts decide what the consumer is told, how a payment is applied, and what the client is owed, so an error in them travels a long way before anybody sees it. The usual cause is a column that was mapped to the wrong bucket, which makes every record in the file wrong in the same way.

## The Totals

[Shared Design Decision 6](../shared/SHARED-0006-file-interface-engine.md) defines the balancing gate. For a placement, the import definition lists the control totals that the client sends, and the gate checks each one that is listed:

> **RECORDS**: the number of records, counted separately for each record type in the file.
>
> **PEOPLE AND DEBTS**: the number of consumer records and the number of debts, which are different numbers.
>
> **NET AMOUNT**: the total placed balance.
>
> **BUCKET AMOUNTS**: the total of each balance bucket, such as principal, interest, and fees.

Each amount is totaled per currency, and amounts in different currencies are never added together. The comparison is exact, to the smallest unit of the currency. Reading an incoming 100 as 100.00 is formatting and changes no value. No setting allows a tolerance.

When the bucket amounts do not agree, the whole file stops, even when the net amount agrees, because a difference between buckets points to the mapping and not to one record. The agency corrects the mapping and runs the file again.

### A Client That Sends No Totals

Some clients send no control totals. The import definition says so, and the gate then uses the totals that HiveAR calculated when it first read the file. Calculated totals prove that everything in the file was processed. They cannot prove that the client's file was complete, so the review and the tally label them as calculated, and two other checks do that work: the check for an incomplete last row in Shared Design Decision 6, and the size check below.

### The Size Check

A file that was cut off exactly at the end of a row has no broken row to find. HiveAR therefore compares each placement of a client that sends no totals with the average of that client's last four clean placements, or of as many as there are, and holds the file for a person when its number of records or its net amount is less than half of that average. The share is a system parameter that a client's settings can override. A client with no clean placement yet has no average, so its file waits for a person. An agency can turn the same check on for any other client, and can add a limit for an unusually large file. The size check asks a question about the business and excuses no difference in the totals.

## Letting a Difference Through

A supervisor can still override the gate with a comment, as Shared Design Decision 6 provides, because a client sometimes confirms by telephone that its own trailer was wrong. The override releases the file and closes nothing. The difference stays on a list of unexplained differences, with its amount, its bucket, and its age, until a person records the explanation. A file that needed an override is not a clean file.

## The Tally

HiveAR keeps a tally for each placement, by number and by amount, and by bucket:

> **RECEIVED**: what the file held when it arrived. These figures never change.
>
> **LOADED**: the debts that were created.
>
> **HELD**: the records that wait for a person.
>
> **REJECTED**: the records that were refused for good, with the reason.
>
> **UNEXPLAINED**: received less loaded, held, and rejected. It should be zero, and anything else goes on the list of unexplained differences.

Suppose a file holds 100 debts for 100,000.00 in total, and 98 of them load for 97,250.00. The other two are held for 2,750.00, and the file balances. No one overrides anything because two records are waiting.

HiveAR compares the opening balances that were actually posted with the file after the load, so the tally reports what happened and not what was intended. It keeps the result of the first load as it was, beside a running result that changes as held records are resolved. Nobody has to combine several reports to learn how a placement ended. Interest that HiveAR adds after the placement belongs to a bucket with an agency origin under [HiveAR Design Decision 5](HIVE-0005-debt-structure-and-balance-composition.md), so it never disturbs the comparison with what the client placed.

### People and Debts

The tally also shows how the consumer records in the file relate to the people on file under [HiveAR Design Decision 2](HIVE-0002-entity-matching-golden-record-and-locale-aware-identity-resolution.md):

> **NEW PEOPLE**: consumer records that matched nobody.
>
> **PEOPLE ALREADY ON FILE**: consumer records that were linked to a person the agency already had.
>
> **ADD-ON DEBTS**: the debts placed for people already on file. A list of them lets the agency decide whether the new debts or the new contact details need further work, such as another round of scrubbing.
>
> **IN DOUBT**: consumer records held because the match was uncertain.

The incoming consumer record is kept as it arrived, with its source and date, whether or not it was linked. For a client that forbids mixing, the tally counts only links among that client's own records, and a same-person relationship to another client's record is shown only to a person who holds the permission to see it.

## Loading Without Approval

Shared Design Decision 6 lets an import definition load automatically after a number of clean files. HiveAR turns that on for placements, and the number is the system parameter defined there, which is 4 by default. A new client's first four clean placements are therefore each approved by a person, and the fifth loads by itself when it passes every check. A client's settings can raise or lower the number, or require approval always, for example because the contract calls for it.

A placement that loads by itself passes the same checks as one that a person approves. Its held records wait for a person, and a finding about the whole file stops it.

Payment imports do not load automatically until the agency turns it on for the import definition, because a payment posts money.

## Batches Keyed by Hand

A person who keys a batch of debts opens it first and declares what it should come to: a control number, a date, the number of people, the number of debts, the total balance, and the bucket amounts where they are known. The batch goes through the same gate, the same checks, the same held records, and the same tally as a file, and it cannot be approved until it balances. Automatic loading does not apply to it. A spreadsheet that a client sends is loaded as a file through an import definition and is not keyed.

## What This Decision Does Not Specify

It does not list the facts that every new debt must carry, and it does not say whether a single debt that is entered on a screen or through the API passes the same checks as a file. It does not say how a purchase is reconciled to its bill of sale. What the client is told is the subject of [HiveAR Design Decision 20](HIVE-0020-placement-acknowledgment.md).

## Implementation Phasing

**HiveAR v1 (MVP):** Control totals by record type, by people and debts, and by bucket. Calculated totals and the size check for clients that send none. The list of unexplained differences. The tally with its first and running results, the counts of people, and the list of add-on debts. Automatic loading of placements after the set number of clean files. The keyed batch with its declared totals.

**HiveAR v2:** Alerts about unexplained differences and about held records that have waited too long, as tasks and the job scheduler arrive.

**Breaking change risk: LOW.** The tally is computed from the import's own events. The bucket totals are optional entries on the import definition.

## Implications For Contributors

No code changes the received totals of a placement, for any reason.

No code adds a tolerance to a comparison of counts or amounts.

A module that defines balance buckets needs to do nothing for them to be totaled, because the gate reads the registry of HiveAR Design Decision 5.

Every way out of staging, whether loading, rejecting, or withdrawing, appears in the tally, so that nothing leaves a placement without being counted.
