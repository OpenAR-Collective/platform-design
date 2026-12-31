---
id: HIVE-0021
title: "Debt Holds and the Action Check"
status: Proposed
version: 0.2
area: hivear
date: 2026-12-30
supersedes: none
license: CC-BY-4.0
---

# HiveAR Design Decision 21: Debt Holds and the Action Check

## Decision

HiveAR will stop work on a debt through a hold, a record that says why work stopped, which actions it stops, and what will end it. A hold belongs to a debt, to one person on a debt, or to a person across all of that person's debts, and a debt can have several at once. Every action on a debt that a hold could stop passes one check first, whoever or whatever starts the action, and the check allows the action only when no hold stops it. Each kind of hold states what it does to each kind of action, and an action that it does not mention is stopped. A hold ends in the way its kind allows and in no other. An agency can let chosen people override its own holds for one action at a time, which is off by default, and nobody overrides a hold that a jurisdiction's rules or a missing authorization requires. Every start, end, refusal, and override is recorded. The core supplies the mechanism and the kinds of action. What a jurisdiction requires a collector to stop, and what lets the work resume, is Compliance Pack content.

## Why One Check

Mistakes come from the one path that did not hear about a change: a batch of letters prepared the night before, a file already on its way to a mailing company, a credit report built from last week's list. A status that each path has to remember to read will be forgotten by one of them. One check that every path must pass is harder to miss, and it gives one place to look when someone asks why something was or was not done.

This is not the legal hold of [Wax Design Decision 13](../wax/WAX-0013-event-chain-integrity-and-tamper-evidence.md), which keeps records from being destroyed and stops no work. It is also not a held record of [Shared Design Decision 6](../shared/SHARED-0006-file-interface-engine.md), which is a line of a file that has not become a debt.

## The Kinds of Action

> **CONTACT**: calling, writing to, or visiting anyone about the debt.
>
> **COLLECT**: asking for payment, or offering a settlement or a payment plan.
>
> **TAKE A PAYMENT**: accepting money that the person offers, and drawing a payment that was arranged earlier. A hold can treat the two differently.
>
> **REPORT**: furnishing information about the debt to a credit bureau. Correcting or deleting what was already furnished is a separate action, because a rule may require it while reporting is stopped.
>
> **SUE**: referring the debt for a lawsuit, filing one, or enforcing a judgment.
>
> **MOVE**: returning, selling, or placing the debt with someone else.

A module can add a kind of action. Interest is not on the list. Whether a balance bears interest stays with the interest setting of [HiveAR Design Decision 5](HIVE-0005-debt-structure-and-balance-composition.md), and a hold leaves that setting alone unless its kind says otherwise.

## A Kind of Hold

> **WHAT A KIND OF HOLD SAYS**
>
> **Reason**: the name that people see, such as "waiting for proof of the debt."
>
> **What it does**: for each kind of action, whether the action is stopped, allowed, or needs a person's approval. An action that the kind leaves out is stopped. A hold that stops contact can name the channels it stops, such as email alone.
>
> **What still may go out**: the message types of [HiveAR Design Decision 23](HIVE-0023-required-wording.md) that the hold lets through, and how many of each, such as one letter that confirms a request to stop.
>
> **What it reaches**: the debt, one person on the debt, or the person.
>
> **What starts it**: an event, such as a dispute of a given type, a fact on the debt, or a person's decision.
>
> **What ends it**: one or more of the endings below.
>
> **Whose rule it is**: a Compliance Pack, a client's contract, or the agency.
>
> **Whether it can be overridden**: no, unless the agency allows it for a kind that is its own or a client contract's.

Compliance Packs, Boilerplate Packs, and agencies define kinds of hold as data. An agency's own kind can stop anything the agency likes. When an agency edits a pack's kind so that it stops less than the pack published, the platform shows the difference, as it does for the contact values of [HiveAR Design Decision 10](HIVE-0010-contact-windows-frequency-and-permission.md).

## How a Hold Ends

> **AN EVENT**: the thing that the hold waited for happened, such as the proof being sent to the person who asked for it.
>
> **A DATE**: a period ran out, such as a waiting period after a notice.
>
> **A COMPLETE LIST**: every item that the hold waits for is on record, such as each document on a list.
>
> **A FACT THAT CHANGED**: the hold rests on a fact about the debt, such as a kind of debt that may never be reported, and it lasts until that fact is corrected. A rule that forbids an action for good is a hold of this kind.
>
> **A PERSON'S DECISION**: someone with the permission for that kind of hold ended it and gave a reason.

A kind that comes from a Compliance Pack ends by a person's decision only where the pack says so. Otherwise a person ends it by recording what it waits for. A hold that was started by mistake, such as one on the wrong debt, can be withdrawn by someone with a permission of its own, with the reason, and it stays in the history marked as a mistake.

A hold shows from its first day what will end it, so that it is never a parking place with no way out. A list shows the holds by reason and age, and puts those that only a person can end at the top.

## More Than One Hold

Holds do not replace one another. A debt may be waiting for proof, and its debtor may have a pending claim of identity theft. Each hold ends on its own, and an action goes ahead only when none of them stops it. The screen shows all of them, because lifting one does not mean the debt can be worked.

A hold on a person reaches every debt of the person, on every record linked under [HiveAR Design Decision 2](HIVE-0002-entity-matching-golden-record-and-locale-aware-identity-resolution.md). Where a client forbids mixing, such a hold crosses the line only when it rests on a fact that crosses it under that decision. A hold on one person on a debt stops action toward that person and leaves the others who owe the debt as they were, unless its kind says that it stops the debt.

## Work That Was Already Scheduled

A letter, a call, or a payment that comes due while a hold stops it does not happen and is not lost. It is listed as waiting. When the last hold that stops it ends, the action is checked again from the start, with today's balance, today's rules, and today's date, and it goes ahead only if it still makes sense. A letter is rendered again and never sent with old figures. Several waiting items do not go out in one burst, because the limits of HiveAR Design Decision 10 still apply to each.

A hold never pauses a deadline of [Wax Design Decision 36](../wax/WAX-0036-deadlines.md), unless the rule behind the deadline says that it does. The time to answer a request keeps running while collection is stopped, and that is usually the reason that collection is stopped.

## The Check

Every path asks the check immediately before it acts, and a path that prepares work in advance asks again when the work leaves. The answer is allowed, stopped, or needs approval, and it names every hold that stopped the action, whose rule each one is, and what will end it.

The check also reads the answers of the checks that already exist: the coverage hold of [HiveAR Design Decision 13](HIVE-0013-compliance-coverage-for-collections.md), the licensing hold of [HiveAR Design Decision 11](HIVE-0011-collector-licensing.md), and, for a contact, the windows, limits, and permissions of HiveAR Design Decision 10. Each of those keeps its own rules and its own way of ending. A path therefore asks one question and gets every reason at once.

## Overriding a Hold

An override lets one action through and leaves the hold in force for everything else. Whether it is possible depends on whose rule the hold is:

> **THE AGENCY'S OWN HOLDS**: the agency decides, for each kind of hold. The default is that nobody can override it. Where the agency allows it, a permission says who may.
>
> **HOLDS FROM A CLIENT'S CONTRACT**: the same choice, with the same default. The agency knows what it agreed with its client.
>
> **HOLDS FROM A COMPLIANCE PACK, AND THE COVERAGE AND LICENSING HOLDS**: nobody can override them, and no setting changes that. They end when what they wait for is on record, or by a person's decision where the rule itself allows one.

An override is made by a person and never by an automated path such as a dialer campaign or a batch of letters. It covers one action on one debt, and the person gives a reason. The record shows who made it, when, why, and which hold it passed, and a list lets the agency review them.

When several holds stop the same action, an override works only if every one of them can be overridden and the person may override each. A contact that passes a hold in this way still has to pass the windows, limits, and permissions of HiveAR Design Decision 10, which has an override of its own.

## Example

A person asks for proof of a debt, and the governing pack says that collection stops until the proof is sent. The dispute is recorded under [HiveAR Design Decision 12](HIVE-0012-disputes.md), and it starts a hold that stops contact, collection, reporting, and suing, lets the proof itself go out, and allows a payment that the person offers. A deadline to send the proof starts on the same day. A letter that was due on Thursday waits. When the proof is recorded as sent, the deadline is met and the hold ends. Thursday's letter is checked again, and it is rendered with the current balance or dropped because it no longer applies.

## What This Decision Does Not Specify

It names no reason that the law gives for stopping. It does not say what follows a bankruptcy, a death, or a claim of identity theft (each needs verification by someone with compliance standing), and it does not say how a hold spreads through a debt group, which is part of the open question on debt group system actions in [OPEN-QUESTIONS.md](../../OPEN-QUESTIONS.md).

## Alternatives Considered

**A status on the debt.** A debt has one status at a time, and it can have three reasons to stop. A status also says nothing about what would end it.

**Each feature keeps its own stop.** Disputes, notices, and claims would each have to be known to every path, and each new reason would mean changing every path again.

**Letting a supervisor override any hold.** It would be convenient, and it would turn every legal stop into a suggestion. The way past a hold that a rule requires is to record what it waits for.

**Letting nobody override any hold.** The agency's own holds are its own business rules, and it knows when an exception makes sense. Without an override, a supervisor would end the hold to make one call, and somebody would have to remember to put it back.

## Implementation Phasing

**HiveAR v1 (MVP):** The hold on a debt, on a person on a debt, and on a person, with its kind, its reason, and its history. The kinds of action and the one check on every path that HiveAR itself runs, inside the command handlers. Holds started by a person or by the events that HiveAR records, with pack values applied at setup. Endings by an event, by a calendar date, by a fact that changed, and by a person. The agency's override setting for each kind of hold, off by default, with its permission and its record. The lists of holds and of waiting work.

**HiveAR v2:** Kinds of hold delivered through the pack pipeline and shown where an agency loosened one. Endings by a complete list, as document storage arrives, and by business days, as calendars arrive. The check called by the dialer, texting, email, and letter integrations.

**Breaking change risk: MEDIUM.** The check sits on every path that acts on a debt, so it has to be there from v1. The kinds of hold and of action are additive.

## Implications For Contributors

Every path that contacts, collects, takes a payment, reports, sues, or moves a debt calls the check immediately before it acts, and a Vendor Integration Module is such a path.

No code reads a debt's status to decide whether an action is allowed.

No code lets an action pass a hold except through a recorded override, and no setting makes a Compliance Pack's hold, the coverage hold, or the licensing hold open to one.

No code stops work without a hold, and no hold is created without saying what ends it.

A new reason to stop is a new kind of hold, which is data. It never needs a change to the paths.
