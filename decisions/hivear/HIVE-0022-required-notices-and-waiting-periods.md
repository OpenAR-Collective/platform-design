---
id: HIVE-0022
title: "Required Notices and Waiting Periods"
status: Proposed
version: 0.1
area: hivear
date: 2026-12-29
supersedes: none
license: CC-BY-4.0
---

# HiveAR Design Decision 22: Required Notices and Waiting Periods

## Decision

HiveAR will know which notices a person is owed, will track each one until it is sent, and will keep back any action that has to wait for one. A notice rule says what causes the notice to be owed, to whom, by when, with what content, by which way of sending, and how long to wait afterward. Two shapes cover the rules: a notice that must follow an event, and a notice that must come before an action. An action that needs a notice first is stopped from the start, and it is released only when the notice was sent in the required way, the wait is over, and the notice did not come back. The rules and their numbers come from Compliance Packs, client contracts, and the agency.

## Two Shapes

> **AFTER AN EVENT**: something happens, and a notice is owed within a period. An example is a notice of rights that is owed soon after the first contact. The period is a deadline of [Wax Design Decision 36](../wax/WAX-0036-deadlines.md). Being late is recorded, and the notice is still owed.
>
> **BEFORE AN ACTION**: an action may not happen until a notice was sent and a period has passed. An example is a notice that a debt will be reported to a credit bureau, followed by a wait. Nothing is late if the agency never takes the action.

One rule can have both shapes, such as a notice that is owed within days of a first contact and that also has to come before a lawsuit.

## What a Notice Rule Says

> **What causes it**: the event that makes the notice owed, or the action that needs it, and the debts and people that the rule reaches.
>
> **To whom**: the person who owes the debt, each such person separately, or someone else, such as an attorney who represents the person.
>
> **Content**: the required blocks of [HiveAR Design Decision 23](HIVE-0023-required-wording.md).
>
> **How it may be sent**: the ways that satisfy the rule, such as mail only, or email where the person agreed to it.
>
> **When it counts as sent**: the day it was mailed, the day it was delivered, or an assumed number of days after mailing.
>
> **The wait**: how long, from which of those days, and which actions wait.
>
> **What a return does**: whether a returned or undeliverable notice starts everything over.
>
> **How often**: once while the agency has the debt, once for each person, again after each conversation, or as the rule says.
>
> **What makes it unnecessary**: such as the debt being paid first, or the content having been in an earlier letter.

## The Notice Record

Each notice that is owed becomes a record on the debt, for one person and one rule:

> **OWED**: it has not been sent.
>
> **SENT**: it went out, with the day, the way, the address, the exact content, and the proof of sending.
>
> **CAME BACK**: it was returned or could not be delivered.
>
> **COMPLETE**: it was sent, and any wait is over.
>
> **NOT OWED**: something made it unnecessary, and the record says what.

One letter can satisfy several rules, such as a national notice and a state's notice in one envelope, when it carries the content of all of them and was sent in a way that each accepts. Each rule keeps its own record and points to the same letter.

## The Wait

While a wait runs, a hold of [HiveAR Design Decision 21](HIVE-0021-debt-holds-and-the-action-check.md) stops the actions that the rule names and no others. A rule that comes before an action places that hold as soon as the rule reaches the debt, so an agency that never sends the notice can never take the action by accident.

The wait is counted from the day that the rule names, never from the day a letter was printed or a file was sent to a mailing company. When an outside company mails the letters, its report of the mailing date is the proof, and until that report arrives the notice is still owed.

> **RETURNED DURING THE WAIT**: the notice is owed again and the hold stays. The address is marked as bad under [HiveAR Design Decision 3](HIVE-0003-demographic-history-golden-record-and-contact-intelligence.md), and a new notice goes to a better address when there is one.
>
> **RETURNED AFTER THE WAIT**: if the action has not been taken, it is stopped again until a person decides. If it has been taken, a person is told. A rule can set either one differently.
>
> **NO USABLE ADDRESS**: the notice stays owed, the action stays stopped, and the debt goes on a list for a person.

## When a Notice Cannot Simply Go Out

A required notice is never dropped silently and never sent in a way that does not count. These cases go to a person before the deadline, with the date shown:

- The person refused contact through the only way that satisfies the rule, and the rule does not say whether the notice may still go.
- The notice is owed in a language or a format that the agency cannot produce.
- The content has a gap, such as an amount that is missing on the debt.
- Two rules require wording that cannot both be satisfied.

A notice passes the action check of HiveAR Design Decision 21 and the contact check of [HiveAR Design Decision 10](HIVE-0010-contact-windows-frequency-and-permission.md) like any other message. A rule that says its notice may go despite a refusal or a hold is an exception that those checks read, and it is recorded with the notice.

## Notices From Someone Else

A notice that the client or an earlier collector sent is recorded as received history under [HiveAR Design Decision 24](HIVE-0024-facts-that-travel-with-a-debt.md). It does not satisfy the agency's own duty unless the rule says that it does, and the cautious default is that it does not.

## Example

A pack says that before a debt is reported, the person must be told by mail and that 14 days must pass. When the debt is placed, reporting is stopped and the notice is not yet sent. The agency mails it on March 3, and the mailing company confirms the date. On March 10 the letter comes back. The wait ends without effect, reporting stays stopped, and a new letter goes to a new address on March 12. It does not come back, and reporting is released on March 26.

## What This Decision Does Not Specify

It names no notice and no period. Which level of a debt group a notice covers when each charge is a debt is an open question in [OPEN-QUESTIONS.md](../../OPEN-QUESTIONS.md), and until it is answered a notice belongs to a debt. How letters are printed and mailed belongs to the open question on the communications modules.

## Implementation Phasing

**HiveAR v1 (MVP):** Notice rules of both shapes, applied at setup. The notice record and its states, with sending recorded by a person or from a mailing company's file. The hold for an action that needs a notice, waits in calendar days, and what a return does. The lists of notices that are owed, came back, or need a person.

**HiveAR v2:** Notices produced and sent by the communications modules, with their proof recorded automatically. Waits in business days. Rules delivered through the pack pipeline.

**Breaking change risk: LOW.** Notice records are additive. The day, the way, and the content of each notice must be recorded from the first one, because they cannot be reconstructed later.

## Implications For Contributors

No code names a notice, a period, or a way of sending.

No code treats a letter as sent because it was printed, queued, or handed to a mailing company.

An action that a notice rule names is stopped until the notice record is complete. No path works out for itself whether a wait is over.
